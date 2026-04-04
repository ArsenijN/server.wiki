# FluxDrop Server — Wiki

Welcome! This wiki covers everything you need to get the server running, keep it updated, and manage it day-to-day.

## Pages

| Page | What it covers |
|------|----------------|
| [Prerequisites](Prerequisites) | Hardware, OS, Python build, SSH setup |
| [Installation](Installation) | Step-by-step first-time setup |
| [Configuration](Configuration) | All environment variables and secrets files |
| [Deployment](Deployment) | Syncing code to the server, systemd services |
| [Admin & Helpers](Admin-and-Helpers) | CLI tools for user and token management |
| [Troubleshooting](Troubleshooting) | Common errors and how to fix them |

## Architecture overview

```
Browser / client
      │
      ├─ HTTPS :64800 ──► server_cdn.py   (FluxDrop API, file serving, auth)
      └─ HTTP  :63512 ──► server_cdn.py   (same handler — redirects auth to HTTPS)

Building station (your laptop / dev PC)
      └─ sync_to_server.sh ──► rsync + SSH ──► remote server
```

Three systemd services run on the remote server:

| Service | Script | Role |
|---------|--------|------|
| `webserver-cdn` | `server_cdn.py` | Main server: API, auth, file hosting |
| `webserver-http` | `server_http.py` | Port 80 → redirect / legacy |
| `webserver-https` | `server_https.py` | Port 443 → redirect / legacy |

The `server_cdn.py` process handles **both** the HTTP and HTTPS ports internally via two `ThreadingHTTPServer` instances — the separate `webserver-http/https` services are thin redirectors for the standard ports (80/443) if your firewall forwards them.

## Quick status check

After deployment, visit:
```
https://<your-domain>/status
```
This page shows HTTP/HTTPS health, DB status, disk usage, and SSL certificate expiry.
