# Troubleshooting

Common problems and how to fix them.

---

## Server won't start

### `ERROR: Certificate file not found` / `PermissionError` on the key
The paths in `CERT_FILE` / `KEY_FILE` don't exist or aren't readable by the service user.
```bash
ls -la /etc/letsencrypt/live/your-domain/
# If using Let's Encrypt, the privkey.pem is root-only by default:
sudo chmod 640 /etc/letsencrypt/live/your-domain/privkey.pem
sudo chown root:your_linux_username /etc/letsencrypt/live/your-domain/privkey.pem
```

### `DB directory is not accessible`
The drive containing `DB_FILE` is unmounted or the directory doesn't exist.
```bash
ls -la ~/servers/self-host/site/Web/secrets/
```

### `ModuleNotFoundError: No module named 'bcrypt'` (or `werkzeug`, `PIL`, `requests`)
The server is running with the wrong Python, or the requirements weren't installed into the venv.
```bash
# Check what Python the service uses
grep ExecStart /etc/systemd/system/webserver-cdn.service
# Should point to /opt/venvs/site_web/bin/python, not /usr/bin/python3
/opt/venvs/site_web/bin/pip install -r ~/servers/self-host/site/Web/requirements.txt
sudo systemctl daemon-reload && sudo systemctl restart webserver-cdn
```

### `Address already in use`
Either an old process is still running, or two servers want the same port.
```bash
sudo ss -ltnp | grep -E ':(8080|8443|63512|64799|64800)\b'
```
If `server_https.py` or `server_http.py` tries to bind the CDN's port (`64800` / `63512`), you set `HTTPS_PORT` / `HTTP_PORT` in `vars.env` — both the CDN and the front servers read those names. Remove them; see [Configuration → Ports](Configuration#ports).

---

## Can't log in / register

### Verification email never arrives
If SMTP isn't configured, no email is sent and the link is written to the log instead:
```bash
journalctl -u webserver-cdn | grep "EMAIL SIMULATION" | tail -5
```
Open the link in a browser and press **Verify my account**. (Opening the link alone doesn't verify the account — that's deliberate, so mail scanners can't verify it.)

If SMTP *is* configured, check the log for the send error, and the spam folder. Transactional providers (Resend, Brevo, SES) usually need `SMTP_USERNAME` set — see [Configuration → Email](Configuration#email).

### `Invalid credentials` even with the correct password
The account may not be verified yet:
```bash
sqlite3 ~/servers/self-host/site/Web/secrets/fluxdrop_users.db \
  "SELECT username, expires_at FROM pending_verifications WHERE username = 'alice';"
```
If it's there, use the verification link (above). If the link expired, the user registers again once the pending entry has expired.

If the account is verified, reset the password with the helper:
```bash
python .helper-set_user_password.py alice new_password
```

---

## Upload / download problems

### "The server is out of storage space right now"
Free space on `SERVE_ROOT` dropped to the reserve (`QUOTA_RESERVE_GB`, default 20 GB, or `QUOTA_RESERVE_PCT` of the disk). Uploads, copies and tar streams are refused until space is freed.
```bash
df -h /srv/fluxdrop/cdn   # your SERVE_ROOT
```

### Upload stalls or fails at the same chunk every time
1. Check disk space on `SERVE_ROOT` (above) and on `UPLOAD_TMP_DIR`.
2. Check `UPLOAD_TMP_DIR` is writable by the service user:
   ```bash
   sudo -u <your-user> touch /mnt/ssd/fluxdrop_upload_sessions/test && rm /mnt/ssd/fluxdrop_upload_sessions/test
   ```
3. Check for stale upload sessions eating disk:
   ```bash
   du -sh /mnt/ssd/fluxdrop_upload_sessions
   sqlite3 ~/servers/self-host/site/Web/secrets/fluxdrop_users.db \
     "SELECT upload_token, filename, last_activity FROM upload_sessions WHERE completed = 0 ORDER BY last_activity;"
   ```
   The server purges unfinished sessions older than `UPLOAD_SESSION_TTL` (48 h) by itself.

### `413 File too large` on share uploads
The file exceeds `MAX_SHARE_UPLOAD_BYTES` (default 500 MB). Override with:
```env
# In secrets/vars.env
MAX_SHARE_UPLOAD_BYTES=1073741824   # 1 GB
```

---

## Frontend problems

### My changes in `TestWeb/` disappeared
`build.sh` regenerates `server/TestWeb` from `server/build/src` on every run. Make frontend changes in `build/src`.

---

## Certificate / HTTPS problems

### Browser shows `NET::ERR_CERT_EXPIRED`
Your Let's Encrypt cert expired. Check renewal:
```bash
sudo certbot renew
sudo systemctl restart webserver-cdn webserver-https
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

### `webserver-http` or `webserver-https` restarts every minute or two
The front servers ping themselves every 30 s; after 3 failures in a row they restart themselves (`os.execv`). This usually means:
- the port isn't reachable from localhost (firewall blocking loopback?), or
- the worker pool is exhausted (raise `HTTPS_MAX_WORKERS`).

Check:
```bash
curl -sk https://127.0.0.1:8443/ | head -5
journalctl -u webserver-https --since "5 minutes ago"
```

### `webserver-cdn` restarts
The CDN has no self-restart, so this is systemd (`Restart=always`) restarting it after a crash. The reason is in the log:
```bash
journalctl -u webserver-cdn --since "10 minutes ago" | grep -iE "error|traceback" -A5
```

---

## Deploying to new hardware — common gotchas

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `bcrypt` / `PIL` import error | Wrong Python / venv not used in service | Point `ExecStart` to `/opt/venvs/site_web/bin/python` |
| DB locked errors under load | DB on a network drive or slow disk | Move `DB_FILE` to a local SSD path |
| Uploads write to wrong place | `SERVE_ROOT` or `UPLOAD_TMP_DIR` not set | Check `vars.env`, verify `df` shows the right mount |
| Unfinished uploads vanish after reboot | `UPLOAD_TMP_DIR` is in `/tmp`, which is cleared | Set `UPLOAD_TMP_DIR` to a persistent path |
| Links in emails point to the wrong host or port | `PUBLIC_BASE_URL` not set behind the proxy | Set `PUBLIC_BASE_URL=https://your-domain` |
| Port already in use | Old process still running, or `HTTPS_PORT` set in `vars.env` | See "Address already in use" above |
| `Permission denied` on cert key | Let's Encrypt key is root-only | `chmod 640` + `chown root:your_user` on `privkey.pem` |
| Passwordless deploy still asks for sudo | sudoers line doesn't match the script's exact command | See [Deployment → Passwordless sudo](Deployment#passwordless-sudo-for-restarts-optional) |
