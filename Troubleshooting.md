# Troubleshooting

Common problems and how to fix them.

---

## Server won't start

### `SSL cert/key not found. Cannot start HTTPS.`
The paths in `CERT_FILE` / `KEY_FILE` don't exist or aren't readable.
```bash
ls -la $CERT_FILE $KEY_FILE
# If using Let's Encrypt, the privkey.pem is root-only by default:
sudo chmod 640 /etc/letsencrypt/live/your-domain/privkey.pem
sudo chown root:your_linux_username /etc/letsencrypt/live/your-domain/privkey.pem
```

### `DB directory is not accessible`
The drive containing `DB_FILE` is unmounted or the directory doesn't exist.
```bash
ls -la $(dirname $DB_FILE)
# Create it if missing:
mkdir -p $(dirname $DB_FILE)
```

### `ModuleNotFoundError: No module named 'bcrypt'` (or `werkzeug`, `requests`)
The server is running with the wrong Python or the venv isn't activated.
```bash
# Check what Python the service uses
cat /etc/systemd/system/webserver-cdn.service | grep ExecStart
# Should point to /opt/venvs/site_web/bin/python, not /usr/bin/python3
# Fix:
sudo nano /etc/systemd/system/webserver-cdn.service
sudo systemctl daemon-reload && sudo systemctl restart webserver-cdn
```

---

## Can't log in / register

### Email verification token never arrives
SMTP isn't configured — the server simulates email and logs the token instead.
```bash
journalctl -u webserver-cdn | grep -i "verification\|token\|email" | tail -20
```
Copy the token from the log and verify manually:
```
https://your-domain:64800/auth/verify?token=<token>
```

### `Invalid credentials` even with the correct password
The account may not be verified. Check:
```bash
sqlite3 $DB_FILE "SELECT username FROM pending_verifications WHERE username = 'alice';"
# If it's there, the email wasn't verified. Promote it manually:
sqlite3 $DB_FILE "
  INSERT OR IGNORE INTO users (username, nickname, email, password_hash, salt)
  SELECT username, nickname, email, password_hash, salt FROM pending_verifications
  WHERE username = 'alice';
  DELETE FROM pending_verifications WHERE username = 'alice';
"
```

Or use the helper to reset the password (which also moves the user to the main table if needed):
```bash
python _helper-set_user_password.py alice new_password
```

---

## Upload / download problems

### Upload stalls or fails at the same chunk every time
1. Check disk space on `SERVE_ROOT`:
   ```bash
   df -h $SERVE_ROOT
   ```
2. Check `UPLOAD_TMP_DIR` is writable:
   ```bash
   touch $UPLOAD_TMP_DIR/test && rm $UPLOAD_TMP_DIR/test
   ```
3. Check for stale upload sessions eating disk:
   ```bash
   du -sh $UPLOAD_TMP_DIR
   sqlite3 $DB_FILE "SELECT upload_token, filename, created_at FROM upload_sessions WHERE completed = 0 ORDER BY created_at;"
   # The server auto-purges sessions older than 48 h — force it:
   sqlite3 $DB_FILE "DELETE FROM upload_sessions WHERE last_activity < datetime('now', '-48 hours') AND completed = 0;"
   ```

### `413 File too large` on share uploads
The file exceeds `MAX_SHARE_UPLOAD_BYTES` (default 500 MB). Override with:
```env
# In secrets/vars.env
MAX_SHARE_UPLOAD_BYTES=1073741824   # 1 GB
```

---

## Certificate / HTTPS problems

### Browser shows `NET::ERR_CERT_EXPIRED`
Your Let's Encrypt cert expired. Check renewal:
```bash
sudo certbot renew
sudo systemctl restart webserver-cdn
```
If renewal is failing, check the certbot logs:
```bash
journalctl -u certbot
```

### Self-signed cert — browser blocks with no bypass option
Some Chromium versions refuse self-signed certs on non-localhost addresses entirely. Options:
- Switch to Let's Encrypt (see [Installation](Installation#step-5--obtain-ssl-certificates))
- Add the cert to your OS trust store: `sudo cp secrets/myCA.pem /usr/local/share/ca-certificates/fluxdrop.crt && sudo update-ca-certificates`

---

## Service keeps restarting

### `webserver-cdn` restarts every 30 seconds
The health-check thread (`health_check_self_ping_http`) detected 3 consecutive failures and called `os.execv` to restart. This usually means:
- The HTTP port is not reachable from localhost (firewall blocking loopback?)
- The DB is unavailable (drive unmounted)

Check:
```bash
curl -s http://127.0.0.1:63512/ | head -5
journalctl -u webserver-cdn --since "5 minutes ago"
```

---

## Deploying to new hardware — common gotchas

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `bcrypt` import error | Wrong Python / venv not used in service | Point `ExecStart` to `/opt/venvs/site_web/bin/python` |
| DB locked errors under load | DB on a network drive or slow disk | Move `DB_FILE` to a local SSD path |
| Uploads write to wrong place | `SERVE_ROOT` or `UPLOAD_TMP_DIR` not set | Check `vars.env`, verify `df` shows the right mount |
| Files disappear after restart | `UPLOAD_TMP_DIR` is `/tmp` and gets cleared | Set `UPLOAD_TMP_DIR` to a persistent path, or accept that in-progress uploads are lost on reboot |
| Port already in use | Old process still running | `sudo fuser -k 63512/tcp 64800/tcp` |
| `Permission denied` on cert key | Let's Encrypt key is root-only | `chmod 640` + `chown root:your_user` on `privkey.pem` |
