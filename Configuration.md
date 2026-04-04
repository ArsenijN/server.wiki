# Configuration

All configuration is done through environment variables. The server loads them from files in the `secrets/` directory at startup — you never need to edit `config.py` directly.

## How it works

`config.py` loads these files in order, if they exist:
```
secrets/smtp.env
secrets/credentials_local.env
secrets/vars.env
```

Each file is a plain `KEY=VALUE` list (lines starting with `#` are comments, blank lines are ignored). Variables already set in the shell environment take priority — `os.environ.setdefault` is used, so the files won't override an environment variable set by systemd.

---

## Full variable reference

### Server & network

| Variable | Default | Description |
|----------|---------|-------------|
| `PUBLIC_DOMAIN` | `arseniusgen.uk.to` | Your public hostname. Used in generated URLs and emails. |
| `HOST` | `0.0.0.0` | Interface to bind to. `0.0.0.0` listens on all interfaces. |
| `HTTP_PORT` | `63512` | HTTP listen port. |
| `HTTPS_PORT` | `64800` | HTTPS listen port. |

### Paths

| Variable | Default | Description |
|----------|---------|-------------|
| `SERVE_ROOT` | `/media/arsen/...` | Root of the CDN / media volume where user files live. Must be on a drive with enough space. |
| `SERVE_DIRECTORY` | `/home/arsen/.../TestWeb` | Root of the static web files (HTML, JS, CSS). |
| `UPLOAD_TMP_DIR` | `.upload_sessions` inside `SERVE_ROOT` | Temporary directory for chunked uploads. **Should be on the same filesystem as `SERVE_ROOT`** to make final `rename()` instant. Set this to a path outside `SERVE_ROOT` for better isolation — e.g. `/tmp/fluxdrop_upload_sessions`. |
| `SECRETS_DIR` | `./secrets` | Directory containing all secret files. |

### Database & logs

| Variable | Default | Description |
|----------|---------|-------------|
| `DB_FILE` | `secrets/fluxdrop_users.db` | SQLite database path. Keep this outside `SERVE_ROOT`. |
| `AUDIT_LOG` | `secrets/audit.log` | Audit log path. |
| `LOG_FILE_HTTP` | `.../logs.txt` | HTTP server log. |
| `LOG_FILE_HTTPS` | `.../logsV2.txt` | HTTPS server log. |
| `LOG_FILE_CDN` | `.../LogsCDN.txt` | CDN server log. |

### SSL

| Variable | Default | Description |
|----------|---------|-------------|
| `CERT_FILE` | `secrets/myCA.pem` | Path to TLS certificate (PEM). For Let's Encrypt, use `fullchain.pem`. |
| `KEY_FILE` | `secrets/myCA.key` | Path to TLS private key (PEM). |

### SMTP (email verification)

| Variable | Default | Description |
|----------|---------|-------------|
| `SMTP_SERVER` | `smtp.gmail.com` | SMTP host. |
| `SMTP_PORT` | `587` | SMTP port (587 = STARTTLS, 465 = SSL). |
| `SMTP_SENDER_EMAIL` | *(empty)* | Sender address. If empty, email is simulated and the verification token is logged instead. |
| `SMTP_SENDER_PASSWORD` | *(empty)* | SMTP password or app password. |

> **Gmail tip:** Use an [App Password](https://myaccount.google.com/apppasswords), not your Google account password. Enable 2FA first.

### Uploads & quotas

| Variable | Default | Description |
|----------|---------|-------------|
| `UPLOAD_CHUNK_SIZE` | `1048576` (1 MB) | Chunk size for the chunked upload protocol. |
| `MAX_JSON_BODY` | `1048576` (1 MB) | Maximum size of any JSON request body. |
| `MAX_SHARE_UPLOAD_BYTES` | `524288000` (500 MB) | Per-file size cap for anonymous share uploads. |
| `MAX_UPLOAD_BYTES` | `10737418240` (10 GB) | Size cap for the legacy single-request upload endpoint. |

---

## Secrets files layout

```
secrets/
├── vars.env                  ← main config (domain, paths, ports)
├── smtp.env                  ← SMTP credentials
├── credentials_local.env     ← any other local overrides
├── fluxdrop_users.db         ← SQLite database (auto-created)
├── audit.log                 ← audit log (auto-created)
├── myCA.pem                  ← TLS certificate
├── myCA.key                  ← TLS private key
└── blklst.txt                ← IP blacklist (one IP per line)
```

Sample files are in `secrets_samples/` — copy and rename without the `.sample` suffix.

---

## Minimal `secrets/vars.env` for a fresh deployment

```env
PUBLIC_DOMAIN=your-domain.example.com
SERVE_ROOT=/srv/fluxdrop/cdn
SERVE_DIRECTORY=/srv/fluxdrop/site/TestWeb
UPLOAD_TMP_DIR=/tmp/fluxdrop_upload_sessions
DB_FILE=/srv/fluxdrop/secrets/fluxdrop_users.db
AUDIT_LOG=/srv/fluxdrop/secrets/audit.log
HTTP_PORT=63512
HTTPS_PORT=64800
CERT_FILE=/etc/letsencrypt/live/your-domain.example.com/fullchain.pem
KEY_FILE=/etc/letsencrypt/live/your-domain.example.com/privkey.pem
```
