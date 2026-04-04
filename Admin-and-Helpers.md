# Admin & Helpers

CLI tools for managing users, passwords, and tokens directly on the server. Useful when the web UI is unavailable or for administrative tasks that don't have a UI yet.

All scripts must be run from the `Web/` directory with the venv active:
```bash
source /opt/venvs/site_web/bin/activate
cd /path/to/server/Web
```

---

## _helper-check_user_password.py

Verifies whether a plaintext password matches what's stored in the database for a given user. Supports both bcrypt (current) and legacy SHA-256 hashes.

```bash
python _helper-check_user_password.py <username> <password>
```

**Output:**
- `MATCH` — password is correct (exit code 0)
- `NO MATCH` — password is wrong (exit code 1)
- Error message to stderr — user not found or environment issue (exit code 1 or 2)

**Example:**
```bash
python _helper-check_user_password.py alice hunter2
# MATCH
```

---

## _helper-set_user_password.py

Resets a user's password directly in the database. Use this when a user is locked out and cannot use the email reset flow, or when you need to set up an account manually.

```bash
python _helper-set_user_password.py <username> <new_password>
```

- Always writes a **bcrypt** hash (rounds=12). Legacy SHA-256 accounts are fully migrated.
- Invalidates all existing sessions for the user — they will need to log in again on all devices.
- Enforces the same 8–1024 character password length limits as the web UI.

**Example:**
```bash
python _helper-set_user_password.py alice new_secure_password_123
# Password updated for 'alice' (bcrypt, rounds=12).
# 2 active session(s) invalidated — user must log in again.
```

---

## _helper-generate_token.py

Mints a file-scoped download token for a specific file and user. Useful for sharing a protected file via a direct link without going through the web UI.

```bash
python _helper-generate_token.py <username> <password> <relative_file_path>
```

- `relative_file_path` — path relative to `SERVE_ROOT`, starting with `/`
- Token is valid for **1 hour** (matching `DOWNLOAD_TOKEN_TTL_SECONDS`)
- The raw token is printed to stdout; the expiry reminder goes to stderr

**Example:**
```bash
python _helper-generate_token.py alice hunter2 /FluxDrop/3/documents/report.pdf
# eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
# (expires in 60 minutes)
```

Use the token in a URL like:
```
https://your-domain:64800/FluxDrop/3/documents/report.pdf?dl_token=<token>
```

---

## Direct database operations

For tasks not covered by the helpers, you can query the SQLite database directly. Always stop the server first if you're making writes, or at minimum take a backup.

```bash
# Open the DB
sqlite3 $DB_FILE
# or if vars.env isn't sourced:
sqlite3 /srv/fluxdrop/secrets/fluxdrop_users.db
```

### Useful queries

```sql
-- List all users
SELECT id, username, nickname, email, is_admin, created_at FROM users;

-- Promote a user to admin
UPDATE users SET is_admin = 1 WHERE username = 'alice';

-- List active sessions
SELECT s.id, u.username, s.expires_at
FROM sessions s JOIN users u ON s.user_id = u.id
WHERE s.expires_at > datetime('now');

-- Revoke all sessions for a user (force logout everywhere)
DELETE FROM sessions WHERE user_id = (SELECT id FROM users WHERE username = 'alice');

-- Check disk quota for a user
SELECT username, quota_bytes, quota_override FROM users WHERE username = 'alice';

-- Set a custom quota (100 GB) and lock it against auto-adjustment
UPDATE users SET quota_bytes = 107374182400, quota_override = 1 WHERE username = 'alice';

-- List recent share access
SELECT token, action, accessed_at FROM share_access_log ORDER BY accessed_at DESC LIMIT 20;
```

---

## Backups

The DB file and secrets should be backed up regularly. A simple cron job:

```bash
crontab -e
```
```cron
# Daily backup of FluxDrop DB and secrets at 03:00
0 3 * * * cp /srv/fluxdrop/secrets/fluxdrop_users.db /srv/fluxdrop/backups/fluxdrop_users_$(date +\%Y\%m\%d).db
```

Keep the `secrets/` directory (especially `myCA.key` / Let's Encrypt private key and the DB) out of version control — the `.gitignore` already handles this.
