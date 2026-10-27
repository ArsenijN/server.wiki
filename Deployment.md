# Deployment

This page covers how to build and push code updates to the server and manage the systemd services.

---

## Build first

On the building station, after any frontend change:
```bash
./build.sh            # --no-minify keeps TestWeb JS/CSS readable for debugging
```
Edit frontend files in `server/build/src`; `build.sh` regenerates `server/TestWeb` from them. See [Installation → Step 1](Installation) for what it does.

---

## sync_to_server.sh setup

The deploy script lives in the repo root. Before first use, create `deploy.env` next to it (gitignored, never synced):

```bash
cp deploy.env.sample deploy.env
nano deploy.env
```

Variables:
```env
REMOTE_USER=your_linux_username
REMOTE_HOST=your-server-ip-or-domain
REMOTE_PORT=22                      # SSH port
SSH_KEY=${HOME}/.ssh/id_ed25519      # private key
REMOTE_SITE=~/servers/self-host/site # Web/, TestWeb/, services/ go under here
REMOTE_SERVICE_USER=your_linux_username
LOCAL_BASE=./server
NO_SUDO_PROMPT=0
```

On Windows, run it from Git Bash (`bash sync_to_server.sh`) or use `sync_to_server.bat`.

### What the script does

1. `rsync` mirrors `server/Web/`, `server/TestWeb/` and `server/services/` to `REMOTE_SITE`, **excluding** `secrets/`, `__pycache__` and `.git` — credentials and the database are never overwritten.
2. Restarts `webserver-http`, `webserver-https` and `webserver-cdn` over SSH. It asks for the remote sudo password, unless `NO_SUDO_PROMPT=1`.
3. Uses SSH `ControlMaster` multiplexing on Linux/macOS — your key passphrase is asked only once. Git Bash on Windows has no multiplexing, so it's asked per rsync call.

### Running a deploy

```bash
./sync_to_server.sh
```

If the server is healthy the whole thing takes about 5–15 seconds. The deployed version is shown on `https://<your-domain>/status`.

> **Warning:** everything outside `secrets/` is overwritten — server scripts, snippets, `TestWeb/` and the `services/` folder. Keep all customisation in `secrets/*.env`, not in the code on the server.

### Cleaning up old files

rsync doesn't delete files that no longer exist locally, so old files can pile up in `Web/` over time. To clean up, delete everything in `Web/` **except `secrets/`** and deploy again. Be careful with `rm -rf` here — deleting `secrets/` loses all credentials and the user database.

---

## Systemd services

Three services run on the server. The `.service` files are in `server/services/` (synced to `REMOTE_SITE/services/`).

| Service | Description |
|---------|-------------|
| `webserver-cdn` | FluxDrop (`server_cdn.py`) — HTTP `:63512`, HTTPS `:64800`, loopback `:64799` |
| `webserver-https` | Public HTTPS front (`server_https.py`, default `:8443`) — static sites and reverse proxy |
| `webserver-http` | Public HTTP front (`server_http.py`, default `:8080`) — same over plain HTTP |

### First-time install

**Edit the service files before copying** — the defaults use the author's user and paths:
```ini
User=your_linux_username
WorkingDirectory=/home/your_linux_username/servers/self-host/site/Web
ExecStart=/opt/venvs/site_web/bin/python server_cdn.py
# webserver-cdn and webserver-https also set:
Environment=OPENSSL_CONF=/home/your_linux_username/servers/self-host/site/services/openssl-tls13-chacha.cnf
```

Then install:
```bash
sudo cp ~/servers/self-host/site/services/webserver-*.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now webserver-cdn webserver-http webserver-https
```

Every deploy overwrites `REMOTE_SITE/services/` but not `/etc/systemd/system/`. After changing a unit file, copy it again and run `daemon-reload`.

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
- [ ] Optional: `apt install libavif-dev` for AVIF avatars
- [ ] Create `SERVE_ROOT` and `UPLOAD_TMP_DIR` and make the service user own them (`UPLOAD_TMP_DIR` ideally on a different drive)
- [ ] Update `deploy.env` (host, port, key, `REMOTE_SITE`)
- [ ] Run `build.sh` and `sync_to_server.sh` to push code
- [ ] Copy `secrets/` from the old server (DB, certs, env files) — or create fresh ones
- [ ] `pip install -r requirements.txt` inside the venv
- [ ] Edit `.service` files to match the new username and paths, copy them to `/etc/systemd/system/`
- [ ] `sudo systemctl daemon-reload && sudo systemctl enable --now webserver-cdn webserver-https webserver-http`
- [ ] Forward ports 80 → 8080 and 443 → 8443
- [ ] If using Let's Encrypt: run `certbot certonly` and update `CERT_FILE` / `KEY_FILE` in `vars.env`
- [ ] Add the certbot deploy hook to restart services on cert renewal
- [ ] Check the `/status` page — all green

---

## Passwordless sudo for restarts (optional)

If you don't want to be prompted for a sudo password on every deploy:

```bash
sudo visudo -f /etc/sudoers.d/fluxdrop-restart
```
Add this line (replace `your_linux_username`; check the path with `command -v systemctl`):
```
your_linux_username ALL=(root) NOPASSWD: /usr/bin/systemctl restart webserver-http.service webserver-https.service webserver-cdn.service
```
The arguments must match the script's command exactly, in the same order. Then set `NO_SUDO_PROMPT=1` in `deploy.env`.

This limits the passwordless privilege to just the restart command — far safer than a blanket `NOPASSWD: ALL`.
