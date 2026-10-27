# Configuration

All configuration is done through environment variables. The servers load them from files in the `secrets/` directory at startup — you never need to edit `config.py` directly.

## How it works

`config.py` loads these files in order, if they exist:
```
secrets/smtp.env
secrets/credentials_local.env
secrets/vars.env
```

Each file is a plain `KEY=VALUE` list (lines starting with `#` are comments, blank lines are ignored). `os.environ.setdefault` is used, so:
- a variable already set in the environment (e.g. `Environment=` in a systemd unit) always wins;
- if the same key is in two files, the **first** file wins (`smtp.env` before `vars.env`).

It doesn't matter much which file a setting is in. By convention mail settings go in `smtp.env` and everything else in `vars.env`. Commented samples of all of them are in `secrets_samples/`.

---

## Full variable reference

### Ports

| Variable | Read by | Default | Description |
|----------|---------|---------|-------------|
| `HOST` | CDN | `0.0.0.0` | Interface the CDN binds to |
| `HTTP_PORT` | CDN (front: fallback) | `63512` | CDN HTTP listen port |
| `HTTPS_PORT` | CDN (front: fallback) | `64800` | CDN HTTPS listen port |
| `FRONT_HTTP_PORT` | `server_http.py` | `8080` | Front HTTP listen port (V0.22.0.6+) |
| `FRONT_HTTPS_PORT` | `server_https.py` | `8443` | Front HTTPS listen port (V0.22.0.6+) |
| `CDN_INTERNAL_PORT` | CDN, `server_https.py` | `64799` | Loopback-only plain-HTTP port the front servers proxy to |
| `CDN_HTTP_PORT` | `server_http.py` | `64799` | Same port as above, under the name `server_http.py` uses |
| `SERVER_IP` | front servers | `0.0.0.0` | Interface the front servers bind to |
| `SERVER_PORT`, `SSL_PORT` | front servers | — | Older fallback names for the front servers' ports |

> ⚠️ The front servers fall back to `HTTP_PORT` / `HTTPS_PORT` when the
> `FRONT_` names aren't set, and every server loads `vars.env`. So setting
> only `HTTPS_PORT=64800` there makes `server_https.py` try to bind 64800 as
> well and fail. Set the `FRONT_` names whenever you set the CDN ones.

### Public URLs

| Variable | Default | Description |
|----------|---------|-------------|
| `PUBLIC_DOMAIN` | `arseniusgen.uk.to` | Your public hostname |
| `PUBLIC_HTTPS_PORT` | `HTTPS_PORT` | Port browsers use; `443` adds no `:port` suffix to links |
| `PUBLIC_BASE_URL` | `https://PUBLIC_DOMAIN[:PUBLIC_HTTPS_PORT]` | Base of every link in emails, share links and upload responses. Behind the reverse proxy set it to e.g. `https://fluxdrop.me` |
| `HSTS_MAX_AGE` | `300` | HSTS `max-age` in seconds. Raise it (e.g. `31536000`) once HTTPS is confirmed working — browsers then refuse plain HTTP for that long |

### Paths

| Variable | Default | Description |
|----------|---------|-------------|
| `SERVE_ROOT` | the author's media drive | Root of the storage volume where user files live (`FluxDrop/<user id>/…`) |
| `SERVE_DIRECTORY` | the author's `…/site/TestWeb` | Root of the static web files |
| `UPLOAD_TMP_DIR` | `/tmp/fluxdrop_upload_sessions` | Upload chunk buffer. On a **different drive** than `SERVE_ROOT` chunks go straight into the destination file; on the same drive they're buffered and copied at the end (slow on HDDs). Avoid a `/tmp` that's cleared on reboot |
| `SECRETS_DIR` | `Web/secrets` | Directory with the secrets. Must be set in the environment, since the files are loaded from it |
| `CDN_UPLOAD_DIR` | `secrets/CDN_uploads` | Shared CDN folder |
| `CATBOX_UPLOAD_DIR` | `CB_uploads` | CatBox API uploads, inside `SERVE_ROOT` |

### Database & logs

| Variable | Default | Description |
|----------|---------|-------------|
| `DB_FILE` | `secrets/fluxdrop_users.db` | SQLite database path (auto-created). Keep it on a local disk, outside `SERVE_ROOT` |
| `AUDIT_LOG` | `secrets/audit.log` | Audit log path |
| `BLACKLIST_FILE` | `secrets/blklst.txt` | IP blacklist, one IP per line |
| `LOG_FILE_HTTP` | the author's `…/Web/logs.txt` | HTTP front server log |
| `LOG_FILE_HTTPS` | the author's `…/Web/logsV2.txt` | HTTPS front server log |
| `LOG_FILE_CDN` | the author's `…/Web/LogsCDN.txt` | CDN log |
| `LOG_RETENTION_DAYS` | `90` | Logs rotate daily; this many days are kept. The Privacy Policy promises 90 — change both together |
| `DEBUG_LOGGING` | `0` | `1` also logs routine static-file requests |

### TLS

| Variable | Default | Description |
|----------|---------|-------------|
| `CERT_FILE` | `secrets/myCA.pem` | TLS certificate (PEM). For Let's Encrypt, use `fullchain.pem` |
| `KEY_FILE` | `secrets/myCA.key` | TLS private key (PEM) |
| `WILDCARD_CERT_FILE` | `/etc/letsencrypt/live/cf-wildcard/fullchain.pem` | Wildcard certificate for subdomains, if you have one |
| `WILDCARD_KEY_FILE` | `/etc/letsencrypt/live/cf-wildcard/privkey.pem` | Its key |

### Email

| Variable | Default | Description |
|----------|---------|-------------|
| `SMTP_SERVER` | `smtp.gmail.com` | SMTP host |
| `SMTP_PORT` | `587` | `587` = STARTTLS, `465` = implicit TLS |
| `SMTP_SENDER_EMAIL` | *(empty)* | Sender address. If empty, no mail is sent and verification links are written to the log (`EMAIL SIMULATION`) |
| `SMTP_SENDER_PASSWORD` | *(empty)* | SMTP password, app password or API key |
| `SMTP_USERNAME` | `SMTP_SENDER_EMAIL` | SMTP login, when it isn't the sender address (Resend, Brevo, Amazon SES…) |
| `SMTP_SENDER_NAME` | `FluxDrop` | Name in the `From:` header |
| `SMTP_REPLY_TO` | *(none)* | Where replies to automated mail go, e.g. `support@…` |
| `CONTACT_EMAIL` | *(empty)* | Public contact address shown in the policies and on the report page |
| `REPORT_NOTIFY_EMAIL` | `CONTACT_EMAIL` | Inbox for new content-report alerts |

> **Gmail tip:** Use an [App Password](https://myaccount.google.com/apppasswords), not your Google account password. Enable 2FA first.

### Uploads, quotas & accounts

| Variable | Default | Description |
|----------|---------|-------------|
| `UPLOAD_CHUNK_SIZE` | `1048576` (1 MB) | Chunk size for the chunked upload protocol |
| `UPLOAD_SESSION_TTL` | `172800` (48 h) | Unfinished upload sessions older than this are purged |
| `MAX_JSON_BODY` | `1048576` (1 MB) | Maximum size of any JSON request body |
| `MAX_SHARE_UPLOAD_BYTES` | `524288000` (500 MB) | Per-file cap for anonymous share uploads |
| `MAX_UPLOAD_BYTES` | `10737418240` (10 GB) | Cap for the legacy single-request upload endpoint |
| `CATBOX_MAX_UPLOAD_BYTES` | `2147483648` (2 GB) | Cap for CatBox API uploads |
| `CATBOX_API_ENABLED` | `1` | Kill switch for the CatBox API: `0` refuses all API requests (upload, delete) with 503; files already uploaded stay downloadable. `urlupload` is always refused |
| `QUOTA_RESERVE_GB` | `20` | Disk space always kept free; uploads, copies and tar streams are refused below it |
| `QUOTA_RESERVE_PCT` | `2` | Same, as % of the disk; the larger of the two is used |
| `DOWNLOAD_TOKEN_TTL` | `3600` | Lifetime of download tokens, in seconds |
| `DELETED_ACCOUNT_PURGE_DAYS` | `30` | Days a deleted account's files wait in `FluxDrop/.deleted_accounts/` before removal |
| `ZIP_JOB_IDLE_STOP` | `20` | Seconds without a status poll before a ZIP folder download stops hashing; it continues when polled again |

Per-user quotas are dynamic (a fair share of the free space, 10–100 GB) unless
an admin pins one in the admin panel.

### Performance

| Variable | Default | Description |
|----------|---------|-------------|
| `HTTPS_MAX_WORKERS` | `400` | HTTPS front server worker threads, created only when needed. Each keep-alive connection holds one for up to 45 s |

### Archive preview

The file list shown when previewing a `.zip` / `.tar` / `.tar.gz`. Listings
are cached on disk, outside user quotas. A `.tar(.gz)` has no index, so a
low-priority background worker reads it once (also right after it's
uploaded) while the preview shows progress. Past a limit the list is shown
truncated.

| Variable | Default | Description |
|----------|---------|-------------|
| `ARCHIVE_TREE_CACHE_DIR` | `secrets/archive_tree_cache` | Where listings are cached |
| `ARCHIVE_TREE_MAX_ENTRIES` | `20000` | Entries listed per archive |
| `ARCHIVE_TREE_MAX_SECONDS` | `900` | Time limit per `.tar(.gz)` |
| `ARCHIVE_TREE_MAX_RATIO` | `200` | Stop when decompressed/compressed exceeds this (zip bombs) |
| `ARCHIVE_TREE_CACHE_KEEP` | `500` | Most recently used listings kept |

### Background hash scanner

Computes checksums of stored files in the background, inside a nightly window
or whenever the server is idle.

| Variable | Default | Description |
|----------|---------|-------------|
| `BG_SCAN_START_UTC`, `BG_SCAN_END_UTC` | `20`, `1` | Scan window in UTC hours (23:00–04:00 EEST) |
| `BG_SCAN_RATE_BYTES` | `5242880` (5 MB/s) | Read throttle |
| `BG_SCAN_READ_BUF` | `2097152` (2 MB) | Read buffer size |
| `BG_SCAN_IDLE` | `1` | Also scan outside the window while the server is idle |
| `BG_SCAN_IDLE_RESCAN_S` | `21600` (6 h) | Gap between idle passes |
| `BG_SCAN_MAX_LOAD` | `0.5` | Pause while the 1-min load average per CPU core is above this |
| `BG_SCAN_NICE` | `19` | `nice` level of the scanner |

### Hardcoded (edit the code)

- **Reverse-proxied hosts** (e.g. Immich): the `_HOST_PROXY` table near the top of `server_https.py`.
- **Paths proxied to the CDN**: `_CDN_PROXY_PREFIXES` in `server_https.py` and `server_http.py`.
- **Quota floor/ceiling** (10 / 100 GB): `config.py`.

---

## Secrets files layout

```
secrets/
├── vars.env                  ← main config (domain, paths, everything non-mail)
├── smtp.env                  ← SMTP credentials and contact addresses
├── credentials_local.env     ← any other local overrides
├── fluxdrop_users.db         ← SQLite database (auto-created)
├── audit.log                 ← audit log (auto-created)
├── myCA.pem                  ← TLS certificate (if not using Let's Encrypt paths)
├── myCA.key                  ← TLS private key
└── blklst.txt                ← IP blacklist (one IP per line)
```

Sample files are in `secrets_samples/` — copy and rename without the `.sample` suffix.

---

## Minimal `secrets/vars.env` for a fresh deployment

```env
PUBLIC_DOMAIN=your-domain.example.com
SERVE_ROOT=/srv/fluxdrop/cdn
SERVE_DIRECTORY=/home/<your-user>/servers/self-host/site/TestWeb
UPLOAD_TMP_DIR=/mnt/ssd/fluxdrop_upload_sessions
CERT_FILE=/etc/letsencrypt/live/your-domain.example.com/fullchain.pem
KEY_FILE=/etc/letsencrypt/live/your-domain.example.com/privkey.pem
```
