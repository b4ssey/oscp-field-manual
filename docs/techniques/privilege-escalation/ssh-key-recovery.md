# Privilege Escalation & Lateral Movement — SSH Private-Key Recovery

Observed on ~3 hosts. An SSH private key left on the host (misplaced, deleted-but-recoverable,
or readable via another flaw) was used to log in as a higher-privileged user or root.

## Patterns exploited

- **Misplaced root key.** A root SSH private key left in an accessible location was used to
  SSH straight in as root.
- **Deleted key recovered from Git.** A private key committed then "deleted" was recovered
  from the repository's object history, its passphrase cracked offline, and used to pivot
  across multiple accounts.
- **Key read via LFI.** A file-inclusion flaw was used to read a trusted private key off
  the filesystem, then authenticate with it.
- **Key planting.** Conversely, write access to a user's `authorized_keys` (via LFI +
  writable path) let an attacker install their *own* key for interactive access.

## Lesson learned

Treat any recovered key material like a credential: crack weak passphrases offline, and try
keys against every user and host. Deleted secrets in version control are not gone — pull
the full history for offline analysis.

## Root cause

Private keys stored insecurely (world/other-readable, committed to VCS, left in backups),
weak or absent passphrases, and `authorized_keys` files writable by the wrong user.

## Defensive remediation

- **Protect private keys:** `0600`, owned by the user, never committed to VCS, never in
  backups or shared locations. Secret-scan repositories.
- **Strong passphrases** on keys; prefer short-lived certificates over long-lived keys.
- **Lock down `authorized_keys`** permissions so other users/flaws can't append to them.
- **Rotate** any key that was ever exposed; disable password-less root SSH and restrict
  root login (`PermitRootLogin prohibit-password` or `no`).
- Monitor for new authorized keys (FIM) and anomalous key-based logins.
