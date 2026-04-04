# Deployment

This page covers how to push code updates to the server and manage the systemd services.

---

## sync_to_server.sh setup

The deploy script lives in the repo root. Before first use, create `deploy.env` next to it:

```bash
cp deploy.env.sample deploy.env
nano deploy.env
```

Key variables:
```env
REMOTE_USER=your_linux_username
REMOTE_HOST=your-server-ip-or-domain
REMOTE_BASE=/home/your_linux_username/server
```

### What the script does

1. `rsync` — mirrors `./server` to the remote, **excluding** `secrets/` (credentials and the DB are never overwritten).
2. Restarts `webserver-cdn`, `webserver-http`, `webserver-https` via `systemctl restart` over SSH.
3. Uses SSH `ControlMaster` multiplexing — your passphrase is only asked once even if multiple rsync passes run.

### Running a deploy

```bash
./sync_to_server.sh
```

That's it. If the server is healthy the whole thing takes about 5–15 seconds.

> **Warning:** The updater replaces `server_cdn.py`, `server_http.py`, `server_https.py`, snippets, and the `TestWeb` folder by default. Any local edits to those files on the server will be overwritten. Keep all customisation in `secrets/vars.env` and `secrets/*.env`, not in the server scripts themselves.

---

## Systemd services

Three services run on the server. The `.service` files are in `server/services/`.

| Service | Description |
|---------|-------------|
| `webserver-cdn` | Main FluxDrop process — handles HTTP `:63512` and HTTPS `:64800` |
| `webserver-http` | Thin HTTP-to-HTTPS redirector on port 80 (if your firewall forwards 80) |
| `webserver-https` | TLS on port 443 (if your firewall forwards 443) |

### First-time install

**Edit the service files before copying** — the defaults use the author's paths:
```bash
nano server/services/webserver-cdn.service
```

Change these fields:
```ini
User=your_linux_username
WorkingDirectory=/home/your_linux_username/server/Web
ExecStart=/opt/venvs/site_web/bin/python server_cdn.py
```

Then install:
```bash
sudo cp server/services/*.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now webserver-cdn webserver-http webserver-https
```

### Useful commands

```bash
# Status
sudo systemctl status webserver-cdn

# Live logs
journalctl -u webserver-cdn -f
journalctl -u webserver-https -f

# Restart after a config change
sudo systemctl restart webserver-cdn

# Stop everything
sudo systemctl stop webserver-cdn webserver-http webserver-https

# Disable autostart
sudo systemctl disable webserver-cdn
```

---

## Deploying on new hardware (checklist)

This is the sequence that avoids the common struggles when moving to a new machine:

- [ ] Install build dependencies (`apt install build-essential libssl-dev ...`)
- [ ] Build Python 3.14 from source (`./configure --enable-optimizations`, `make altinstall`)
- [ ] Create venv at `/opt/venvs/site_web`
- [ ] `pip install -r requirements.txt` inside the venv
- [ ] Install `imagemagick libmagickwand-dev`
- [ ] Create `SERVE_ROOT` directory and ensure the running user owns it
- [ ] Set `UPLOAD_TMP_DIR` to a path **outside** `SERVE_ROOT` (e.g. `/tmp/fluxdrop_upload_sessions`)
- [ ] Copy `secrets/` from old server (DB, certs, env files) — or create fresh ones
- [ ] Edit `.service` files to match new username and paths
- [ ] Run `sync_to_server.sh` to push code
- [ ] `sudo systemctl daemon-reload && sudo systemctl enable --now webserver-cdn`
- [ ] Check `/status` page — all green
- [ ] If using Let's Encrypt: run `certbot certonly` and update `CERT_FILE` / `KEY_FILE` in `vars.env`
- [ ] Add certbot deploy hook to restart services on cert renewal

---

## Passwordless sudo for restarts (optional)

If you don't want to be prompted for a sudo password on every deploy:

```bash
sudo visudo -f /etc/sudoers.d/fluxdrop-restart
```
Add this line (replace `your_linux_username`):
```
your_linux_username ALL=(ALL) NOPASSWD: /bin/systemctl restart webserver-cdn webserver-http webserver-https
```

This limits the passwordless privilege to just the restart command — far safer than a blanket `NOPASSWD: ALL`.
