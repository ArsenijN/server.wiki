# Admin & Helpers

How to manage users, reports and notices — through the web UI where possible, and with CLI tools or SQL when the UI is unavailable.

---

## Admin panel (web UI)

Log in with an admin account (see [Installation → Step 9](Installation)) and open **Admin panel** from the profile menu:

- **Users** — list accounts with their storage use (sizes show "calculating…" until the cache is warm), edit quotas (pin a fixed one or keep it dynamic), delete accounts. A deleted account's files move to `FluxDrop/.deleted_accounts/` and are purged after `DELETED_ACCOUNT_PURGE_DAYS` (30); its share links, tokens and IP Beacon devices are removed right away.
- **Reports** — content reports sent from share pages and the `/report` form, with an open-report counter and filters. Actions: disable the share link, delete the CDN file, mark resolved, dismiss, reopen. New reports are also emailed to `REPORT_NOTIFY_EMAIL`.

### Notices and the message board

Notices (the pop-up banner shown in FluxDrop) are posts on the status page's message board. On `https://<your-domain>/status`, use the bottom-right **Admin** pill → **Message Board**: post as usual, then press 📢 on the post, choose level / duration, optionally fill in the Ukrainian text, and save. Press 📢 again to edit, or **Stop showing** to pull it while keeping the post.

Levels are `info`, `ok`, `warning`, `critical`. Only `critical` re-shows after a user dismisses it. The same can be done over the API — see the README's "Posting a notice" section.

---

## CLI helpers

All scripts must be run from the `Web/` directory with the venv active:
```bash
source /opt/venvs/site_web/bin/activate
cd ~/servers/self-host/site/Web
```

### .helper-list_users.py

Lists all accounts, including the admin flag and quota columns.
```bash
python .helper-list_users.py [--db path/to/fluxdrop_users.db]
```

### .helper-check_user_password.py

Checks whether a plaintext password matches the stored hash, and reports which hash scheme matched.

```bash
python .helper-check_user_password.py <username> <password>
```

**Output:**
- `MATCH — <scheme>` — password is correct (exit code 0)
- `NO MATCH` — password is wrong (exit code 1)
- Error message to stderr — user not found (1) or environment issue (2)

### .helper-set_user_password.py

Resets a user's password directly in the database — for a locked-out user, or to set up an account manually.

```bash
python .helper-set_user_password.py <username> <new_password>
```

- Always writes the current scheme (bcrypt over a SHA-256 pre-hash, rounds=12); legacy accounts are migrated.
- Invalidates all existing sessions for the user — they will need to log in again on all devices.
- Enforces the same password length limits as the web UI.

**Example:**
```bash
python .helper-set_user_password.py alice new_secure_password_123
# Password updated for 'alice' (bcrypt, rounds=12).
# 2 active session(s) invalidated — user must log in again.
```

### .helper-generate_token.py

Mints a file-scoped download token, to share a protected file by direct link without the web UI.

```bash
python .helper-generate_token.py <username> <password> <file_path>
```

- `file_path` — either as the web UI lists it (`/documents/report.pdf`) or the full form (`/FluxDrop/3/documents/report.pdf`)
- Valid for `DOWNLOAD_TOKEN_TTL` seconds (default 1 hour)
- The token goes to stdout; the ready-made download URL and the expiry go to stderr

**Example:**
```bash
python .helper-generate_token.py alice hunter2 /documents/report.pdf
# 3f9c…
# URL: https://fluxdrop.me/api/v1/download/FluxDrop/3/documents/report.pdf?dl_token=3f9c…
# (expires in 60 minutes)
```

---

## Direct database operations

For tasks not covered by the UI or helpers, query the SQLite database directly. Take a backup first, and stop the server if you're making writes.

```bash
sqlite3 ~/servers/self-host/site/Web/secrets/fluxdrop_users.db
```

Foreign keys are enforced by the server (`PRAGMA foreign_keys = ON`), but **not** by the `sqlite3` shell unless you turn them on — prefer the admin panel for deleting users.

### Useful queries

```sql
-- List all users
SELECT id, username, nickname, email, is_admin, created_at FROM users;

-- Promote a user to admin
UPDATE users SET is_admin = 1 WHERE username = 'alice';

-- List active sessions (expires_at is UTC, like datetime('now'))
SELECT s.id, u.username, s.expires_at
FROM sessions s JOIN users u ON s.user_id = u.id
WHERE s.expires_at > datetime('now');

-- Revoke all sessions for a user (force logout everywhere)
DELETE FROM sessions WHERE user_id = (SELECT id FROM users WHERE username = 'alice');

-- Check the quota for a user (NULL = dynamic)
SELECT username, quota_bytes, quota_override FROM users WHERE username = 'alice';

-- Set a custom quota (100 GB) and lock it against auto-adjustment
UPDATE users SET quota_bytes = 107374182400, quota_override = 1 WHERE username = 'alice';

-- List recent share access
SELECT token, action, accessed_at FROM share_access_log ORDER BY accessed_at DESC LIMIT 20;

-- Open content reports
SELECT id, created_at, reason, target_url FROM content_reports WHERE status = 'open';
```

---

## Backups

The DB file and secrets should be backed up regularly. A simple cron job that uses SQLite's online backup (safe while the server is running):

```bash
crontab -e
```
```cron
# Daily backup of the FluxDrop DB at 03:00
0 3 * * * sqlite3 /home/<your-user>/servers/self-host/site/Web/secrets/fluxdrop_users.db ".backup '/srv/fluxdrop/backups/fluxdrop_users_$(date +\%Y\%m\%d).db'"
```

Keep the `secrets/` directory (especially the TLS private key and the DB) out of version control — the `.gitignore` already handles this.
