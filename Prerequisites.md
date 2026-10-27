# Prerequisites

## What you need

### Remote server
- Any Linux distro (Debian/Ubuntu recommended — the instructions below target it)
- At least one open port reachable from the internet (or a reverse proxy in front)
- A domain name or static IP you control
- SSH access with your public key installed

### Building station (your laptop / dev PC)
- Linux preferred; Windows works via WSL or Git Bash
- `git`, `rsync`, `ssh`, Node.js + npm installed
- A local clone of the repository

### Domain & SSL
- A domain or subdomain you control
- A **Let's Encrypt** certificate (recommended) — see [Installation](Installation) step 5
- Self-signed certs work for local testing but browsers will show warnings

---

## Python

The server requires **Python 3.14+**. Most system packages only ship 3.11–3.12, so you need to build it from source or use a pre-built binary.

### Option A — Build from source (recommended for production)

#### 1. Install build dependencies
```bash
sudo apt update
sudo apt install -y \
  build-essential libssl-dev zlib1g-dev \
  libncurses5-dev libncursesw5-dev libreadline-dev \
  libsqlite3-dev libgdbm-dev libdb5.3-dev libbz2-dev \
  libexpat1-dev liblzma-dev libffi-dev uuid-dev \
  wget tk-dev
```

#### 2. Download and extract
```bash
cd /usr/local/src
sudo wget https://www.python.org/ftp/python/3.14.3/Python-3.14.3.tar.xz
sudo tar -xf Python-3.14.3.tar.xz
cd Python-3.14.3
```

#### 3. Configure and compile
`--enable-optimizations` enables PGO (profile-guided optimisation) — about 10–20 % faster at runtime, but takes 5–15 minutes to compile.
```bash
sudo ./configure \
  --enable-optimizations \
  --with-ensurepip=install \
  --prefix=/usr/local

sudo make -j$(nproc)
```

#### 4. Install alongside system Python
Use `altinstall` — it will **not** overwrite `/usr/bin/python3`.
```bash
sudo make altinstall
# binary lands at /usr/local/bin/python3.14
```

#### 5. Verify
```bash
/usr/local/bin/python3.14 --version   # → Python 3.14.3
```

The server is developed and tested on 3.14.3. To upgrade later, repeat steps 2–4 with the new tarball, then recreate the venv:
```bash
sudo rm -rf /opt/venvs/site_web
sudo /usr/local/bin/python3.14 -m venv /opt/venvs/site_web
source /opt/venvs/site_web/bin/activate
pip install -r requirements.txt
```

### Option B — deadsnakes PPA (Ubuntu only, easier but less control)
```bash
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.14 python3.14-venv python3.14-dev
```

---

## Virtual environment

Create the venv on the **server** (not the building station):
```bash
sudo mkdir -p /opt/venvs
sudo /usr/local/bin/python3.14 -m venv /opt/venvs/site_web
```

Activate it whenever you need to install packages or run scripts manually:
```bash
source /opt/venvs/site_web/bin/activate
python --version   # → Python 3.14.x
deactivate         # when done
```

---

## Other dependencies

### libavif (optional, server)
Avatars are converted with Pillow. With libavif installed they're saved as
AVIF; without it Pillow falls back to WebP, then JPEG.
```bash
sudo apt install libavif-dev
```

> ImageMagick is **no longer needed**. The verification email's icon is now
> extracted with Pillow, and `wand` was removed from `requirements.txt`
> (V0.22.0.6). An old venv can drop it with `pip uninstall wand requests`.

### Node.js + npm (building station)
Needed for `build.sh`: Tailwind CSS, the locale bundle and esbuild
minification.
```bash
# Install via nvm (preferred) or the system package
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo bash -
sudo apt install nodejs
# then, once, in the repo root:
npm install
```
The frontend is built on the building station, not on the server.

### brotli (optional, building station)
If the `brotli` tool is installed, `build.sh` writes `.br` copies of text
assets next to the `.gz` ones, and the servers send them to browsers that
accept Brotli.
```bash
sudo apt install brotli
```

---

## SSH key setup

If you haven't already hardened SSH on the server:

```bash
# On your building station — generate a key if you don't have one
ssh-keygen -t ed25519 -C "fluxdrop-deploy"

# Copy it to the server
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@your-server

# On the server — disable password auth
sudo nano /etc/ssh/sshd_config
# Set: PasswordAuthentication no
#      PubkeyAuthentication yes
sudo systemctl restart sshd
```
