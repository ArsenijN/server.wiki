# Installation

Complete first-time setup from a clean server. If you're coming from a previous install, see [Deployment](Deployment) instead.

**Estimated time:** 20–40 minutes, mostly waiting for Python to compile.

---

## Step 1 — Clone the repository (building station)

Do this on your **building station** (laptop/PC), not the server.
```bash
git clone https://github.com/ArsenijN/server
cd server/server/Web
```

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

---

## Step 4 — Install Python dependencies (server)

Still on the server, inside the venv:
```bash
pip install -r /path/to/server/Web/requirements.txt
```

Or deploy first (Step 7) and then install from the deployed path:
```bash
pip install -r /home/<user>/server/Web/requirements.txt
```

Core packages installed:
- `bcrypt` — password hashing
- `requests` — outbound HTTP (connectivity checks)
- `werkzeug` — multipart form parsing (replaces deprecated `cgi` module)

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

Point the config to them via `secrets/vars.env`:
```env
CERT_FILE=/etc/letsencrypt/live/your-domain.example.com/fullchain.pem
KEY_FILE=/etc/letsencrypt/live/your-domain.example.com/privkey.pem
```

Set up auto-renewal:
```bash
sudo systemctl enable --now certbot.timer
# Test renewal without actually renewing:
sudo certbot renew --dry-run
```

After renewal, the server needs a restart to pick up the new cert. Add a deploy hook:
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

## Step 6 — Configure secrets

Create the secrets directory and fill in your values:
```bash
cd server/Web
mkdir -p secrets
cp secrets_samples/credentials_local.env.sample secrets/credentials_local.env
cp secrets_samples/smtp.env.sample               secrets/smtp.env
cp secrets_samples/blklst.txt.sample             secrets/blklst.txt
```

Edit `secrets/vars.env` (create it if it doesn't exist):
```env
PUBLIC_DOMAIN=your-domain.example.com
SERVE_ROOT=/srv/fluxdrop/cdn
SERVE_DIRECTORY=/srv/fluxdrop/site/TestWeb
UPLOAD_TMP_DIR=/tmp/fluxdrop_upload_sessions
HTTP_PORT=63512
HTTPS_PORT=64800
CERT_FILE=/etc/letsencrypt/live/your-domain.example.com/fullchain.pem
KEY_FILE=/etc/letsencrypt/live/your-domain.example.com/privkey.pem
DB_FILE=/srv/fluxdrop/secrets/fluxdrop_users.db
AUDIT_LOG=/srv/fluxdrop/secrets/audit.log
```

See [Configuration](Configuration) for a full variable reference.

---

## Step 7 — Create required directories (server)

```bash
sudo mkdir -p /srv/fluxdrop/cdn
sudo mkdir -p /srv/fluxdrop/site/TestWeb
sudo mkdir -p /tmp/fluxdrop_upload_sessions
sudo mkdir -p /srv/fluxdrop/secrets
sudo chown -R <your-user>:<your-user> /srv/fluxdrop
```

Replace `<your-user>` with the Linux user the server will run as.

---

## Step 8 — Deploy the code

From your **building station**:
```bash
./sync_to_server.sh
```

If this is your first time, set up `sync_to_server.sh` first — see [Deployment](Deployment).

---

## Step 9 — Install systemd services (server)

```bash
# Edit the service files to match your user and paths BEFORE copying
nano ../services/webserver-cdn.service
# Change: User=, WorkingDirectory=, ExecStart= to your actual values

sudo cp ../services/*.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now webserver-cdn webserver-https webserver-http
```

Check that they started correctly:
```bash
sudo systemctl status webserver-cdn
journalctl -u webserver-cdn -f
```

---

## Step 10 — Create the first admin user

The server has no built-in sign-up bypass for admins. Register normally through the web UI, then promote via the database:

```bash
source /opt/venvs/site_web/bin/activate
cd /path/to/server/Web

# 1. Register via the browser at https://your-domain/fluxdrop_pp/
# 2. Verify your email (check logs if SMTP isn't set up yet — the token is printed there)
# 3. Promote to admin:
sqlite3 $DB_FILE "UPDATE users SET is_admin = 1 WHERE username = 'your_username';"

# Verify:
sqlite3 $DB_FILE "SELECT id, username, is_admin FROM users;"
```

---

## Step 11 — Verify the installation

1. Open `https://your-domain/status` — all indicators should be green
2. Open `https://your-domain/fluxdrop_pp/` — you should see the FluxDrop UI
3. Log in with your admin account
4. Upload a small test file and download it back

If anything is wrong, see [Troubleshooting](Troubleshooting).
