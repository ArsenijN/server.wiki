# FluxDrop Server — Wiki

Welcome! This wiki covers everything you need to get the server running, keep it updated, and manage it day-to-day.

*Last checked against the code: V0.21.1.21 (October 2026).*

## Pages

| Page | What it covers |
|------|----------------|
| [Prerequisites](Prerequisites) | Hardware, OS, Python build, Node.js, SSH setup |
| [Installation](Installation) | Step-by-step first-time setup |
| [Configuration](Configuration) | All environment variables and secrets files |
| [Deployment](Deployment) | Building, syncing code to the server, systemd services |
| [Admin & Helpers](Admin-and-Helpers) | Admin panel, CLI tools, database queries, backups |
| [Troubleshooting](Troubleshooting) | Common errors and how to fix them |

## Architecture overview

```
Browser / client
      │
      ├─ :443 (forwarded to server_https.py, default 8443)
      │     ├─ static files from SERVE_DIRECTORY (TestWeb/), incl. the FluxDrop app
      │     ├─ /api/, /auth/, /share/, /status, /FluxDrop/, … ──► server_cdn.py (127.0.0.1:64799)
      │     └─ hosts listed in _HOST_PROXY (e.g. Immich) ──► their own backends
      │
      ├─ :80 (forwarded to server_http.py, default 8080)
      │     └─ same as above over plain HTTP; fluxdrop.me redirects to HTTPS
      │
      └─ :64800 / :63512 ──► server_cdn.py directly (HTTPS / HTTP, optional)

Building station (your laptop / dev PC)
      └─ build.sh, then sync_to_server.sh ──► rsync + SSH ──► remote server
```

Three systemd services run on the remote server:

| Service | Script | Role |
|---------|--------|------|
| `webserver-cdn` | `server_cdn.py` | FluxDrop: API, auth, file hosting, CatBox API, status page. Listens on `HTTP_PORT` (63512), `HTTPS_PORT` (64800) and a loopback-only port `CDN_INTERNAL_PORT` (64799) for the proxies |
| `webserver-https` | `server_https.py` | Public HTTPS front: static sites and reverse proxy (to the CDN and to other services such as Immich) |
| `webserver-http` | `server_http.py` | Public HTTP front: same role over plain HTTP, redirects fluxdrop.me to HTTPS |

An optional fourth service, `ip_beacon`, runs on *client* devices and reports their public IP to FluxDrop.

## Quick status check

After deployment, visit:
```
https://<your-domain>/status
```
This page shows HTTP/HTTPS health, DB status, disk usage, SSL certificate expiry, the deployed version, incidents and the message board.
