# Privilege Escalation — Credential Harvesting & Reuse

One of the most productive patterns in the whole set (~6 hosts reached root this way, and
many more used it for lateral movement). Secrets left on the host were recovered and reused
against `root` or another user.

## Where credentials were found

- **Application config files** under `/var/www` (`database.php`, `config.php`,
  `connect.php`, `.env`) — plaintext DB/service passwords, frequently reused for `root`.
- **Mail spools** — `/var/mail/`, `/var/spool/mail/` held plaintext passwords and
  operational notes left by administrators.
- **Service / embedded databases** — a plaintext root password stored in an SMTP property;
  user passwords (sometimes double-Base64 "obfuscated") in application DB tables.
- **Backup logs** — a root password inadvertently printed in a tool's processing warning.
- **Process memory** — dumping a running password-manager process (via a sudo-allowed
  `gcore`) exposed the plaintext root password.
- **Free-text DB fields** — passwords hidden in notes/comment/reason columns, not the
  obvious user table.
- **Running processes** — `pspy` caught a root `mysqldump` with credentials on its
  command line.

## Lessons learned

- Maintain one running list of every credential/hash and **try each against every service
  and user** (`su`, SSH, DB, app). Reuse was the recurring win.
- Look past the obvious columns — check secondary tables and free-text fields.
- Decode layered obfuscation (e.g. double-Base64) rather than assuming it's a hash.

## Root cause

Plaintext secrets stored on disk, in databases, in logs, in process memory, and in config;
plus password reuse across accounts and services.

## Defensive remediation

- **No plaintext secrets at rest** — use a secrets manager / vault; inject at runtime.
- **Unique credentials per service and account**; eliminate reuse (this breaks the chain).
- **Restrict file permissions** on config, mail spools, and backups; keep secrets out of
  logs and out of command lines (use config files/env, and protected process listings
  — `hidepid`).
- **Hash stored passwords** with a strong algorithm; never store recoverable passwords.
- **Rotate** anything that could have been exposed; monitor for credential-stuffing-style
  internal reuse.
