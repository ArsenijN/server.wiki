# Installation

Complete first-time setup from a clean server. If you're coming from a previous install, see [Deployment](Deployment) instead.

**Estimated time:** 20–40 minutes, mostly waiting for Python to compile.

---

## Step 1 — Clone and build (building station)

Do this on your **building station** (laptop/PC), not the server. You need
Node.js + npm (see [Prerequisites](Prerequisites)).
```bash
git clone https://github.com/ArsenijN/server
cd server
npm install   # first time only
./build.sh
```

`build.sh` checks the locale files, regenerates the locale bundle, builds
Tailwind CSS, syncs `server/build/src` → `server/TestWeb`, minifies the TestWeb
JS/CSS (with source maps; `--no-minify` to skip) and pre-compresses text
assets. Edit frontend files in `server/build/src` only — `TestWeb` is
overwritten on every build.

---

## Step 2 — Install Python on the server

SSH into the server and follow [Prerequisites → Python](Prerequisites#python).

---

## Step 3 — Create the virtual environment (server)

```bash
sudo mkdir -p /opt/venvs
sudo /usr/local/bin/python3.14 -m venv /opt/venvs/site_web
source /opt/venvs/site_web/bin/activate
```

Any path works — just update `ExecStart=` in the `.service` files to match.

---

## Step 4 — Create required directories (server)

```bash
sudo mkdir -p /srv/fluxdrop/cdn               # SERVE_ROOT — user files
sudo mkdir -p /mnt/ssd/fluxdrop_upload_sessions  # UPLOAD_TMP_DIR — ideally another drive
sudo chown -R <your-user>:<your-user> /srv/fluxdrop /mnt/ssd/fluxdrop_upload_sessions
```

Replace `<your-user>` with the Linux user the services will run as. The site
itself (`Web/`, `TestWeb/`, `services/`) is created by the first deploy under
`REMOTE_SITE` (default `~/servers/self-host/site`).

Put `UPLOAD_TMP_DIR` on a **different drive** than `SERVE_ROOT` if you can:
chunks are then written straight into the destination file. On the same drive
they're buffered and copied at the end, which is slow on an HDD. Avoid `/tmp`
if it's cleared on reboot — unfinished uploads would be lost.

---

## Step 5 — Obtain SSL certificates

### Let's Encrypt (recommended)

```bash
sudo apt install certbot
sudo certbot certonly --standalone \
  --preferred-challenges http \
  -d your-domain.example.com
```

Certificates land in `/etc/letsencrypt/live/your-domain.example.com/`.
`privkey.pem` is root-only by default; let the service user read it:
```bash
sudo chmod 640 /etc/letsencrypt/live/your-domain.example.com/privkey.pem
sudo chown root:<your-user> /etc/letsencrypt/live/your-domain.example.com/privkey.pem
```

Set up auto-renewal:
```bash
sudo systemctl enable --now certbot.timer
# Test renewal without actually renewing:
sudo certbot renew --dry-run
```

After renewal, the servers need a restart to pick up the new cert. Add a deploy hook:
```bash
sudo nano /etc/letsencrypt/renewal-hooks/deploy/restart-fluxdrop.sh
```
```bash
#!/bin/bash
systemctl restart webserver-cdn webserver-https
```
```bash
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/restart-fluxdrop.sh
```

### Self-signed (local testing only)

```bash
openssl req -x509 -newkey rsa:4096 -keyout secrets/myCA.key \
  -out secrets/myCA.pem -days 365 -nodes \
  -subj "/CN=localhost"
```
Browsers will show a security warning — this is expected with self-signed certs.

---

## Step 6 — Deploy the code

Set up `deploy.env` first — see [Deployment](Deployment). Then, from your
**building station**:
```bash
./sync_to_server.sh
```

The services aren't installed yet, so the restart at the end of the script
fails on the first run — that's expected.

---

## Step 7 — Configure secrets (server)

Secrets live in `Web/secrets/`, which git ignores and deploys never overwrite.
```bash
cd ~/servers/self-host/site/Web     # your REMOTE_SITE/Web
mkdir -p secrets
cp secrets_samples/vars.env.sample              secrets/vars.env
cp secrets_samples/smtp.env.sample              secrets/smtp.env
cp secrets_samples/credentials_local.env.sample secrets/credentials_local.env
cp secrets_samples/blklst.txt.sample            secrets/blklst.txt
chmod 700 secrets
```

Edit `secrets/vars.env`:
```env
PUBLIC_DOMAIN=your-domain.example.com
SERVE_ROOT=/srv/fluxdrop/cdn
SERVE_DIRECTORY=/home/<your-user>/servers/self-host/site/TestWeb
UPLOAD_TMP_DIR=/mnt/ssd/fluxdrop_upload_sessions
CERT_FILE=/etc/letsencrypt/live/your-domain.example.com/fullchain.pem
KEY_FILE=/etc/letsencrypt/live/your-domain.example.com/privkey.pem
```

> **Don't set `HTTP_PORT` / `HTTPS_PORT` in `vars.env`** unless you know you
> need to: the CDN *and* the HTTP/HTTPS front servers read those same names,
> so a value there makes both try to bind the same port. See
> [Configuration → Ports](Configuration#ports).

Fill in `secrets/smtp.env` if you want real email (otherwise verification
links are written to the log). See [Configuration](Configuration) for every
variable.

Install the Python dependencies from the deployed copy:
```bash
source /opt/venvs/site_web/bin/activate
pip install -r requirements.txt
```

---

## Step 8 — Install systemd services (server)

```bash
cd ~/servers/self-host/site/services
# Edit the service files to match your user and paths BEFORE copying:
#   User=, WorkingDirectory=, ExecStart=, Environment=OPENSSL_CONF=
nano webserver-cdn.service webserver-https.service webserver-http.service

sudo cp webserver-*.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now webserver-cdn webserver-https webserver-http
```

Check that they started correctly:
```bash
sudo systemctl status webserver-cdn
journalctl -u webserver-cdn -f
```

Forward ports 80 and 443 on your router/firewall to the front servers
(`server_http.py` defaults to 8080, `server_https.py` to 8443).

---

## Step 9 — Create the first admin user

There's no built-in admin sign-up. Register normally through the web UI, then promote via the database:

```bash
# 1. Register at https://your-domain/fluxdrop_pp/
# 2. Open the verification link from the email and press "Verify my account".
#    Without SMTP, the link is in the log:
journalctl -u webserver-cdn | grep "EMAIL SIMULATION" | tail -1
# 3. Promote to admin:
sqlite3 ~/servers/self-host/site/Web/secrets/fluxdrop_users.db \
  "UPDATE users SET is_admin = 1 WHERE username = 'your_username';"
```

Check the result with the helper (from `Web/`, venv active):
```bash
python .helper-list_users.py
```

---

## Step 10 — Verify the installation

1. Open `https://your-domain/status` — all indicators should be green
2. Open `https://your-domain/fluxdrop_pp/` — you should see the FluxDrop UI
3. Log in with your admin account; the admin panel is in the profile menu
4. Upload a small test file and download it back

If anything is wrong, see [Troubleshooting](Troubleshooting).
