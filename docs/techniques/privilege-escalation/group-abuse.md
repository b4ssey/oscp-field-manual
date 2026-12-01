# Privilege Escalation — Supplementary-Group Abuse

Observed on 1 host. Membership in a powerful supplementary group granted indirect root
without any sudo rights.

## Pattern exploited

- **`disk` group → raw filesystem read.** A user in the `disk` group could access the raw
  block device with `debugfs`, reading `/etc/shadow` directly off the device (bypassing
  file permissions), cracking the root hash offline, and authenticating via `su`.

  ```bash
  id                       # reveals 'disk' (or docker, lxd, adm, shadow...) membership
  debugfs /dev/sdaX        # read arbitrary files, e.g. /etc/shadow, off the raw device
  ```

Other high-risk groups to check: `docker` / `lxd` (container → host root), `adm` (log
access), `shadow` (hash access), `video`/`disk` (raw device access).

## Lesson learned

Check `id`/`groups` immediately after landing a shell. An unusual group is a self-contained
escalation path that `sudo -l` will not reveal.

## Root cause

A user or service account placed in a privileged group whose powers (raw device access,
container control) are equivalent to root, usually for convenience.

## Defensive remediation

- **Don't add users to powerful groups** (`disk`, `docker`, `lxd`, `shadow`, `adm`) unless
  strictly required; treat membership as granting root.
- **Audit group membership** regularly and remove unexplained entries.
- Where container management is needed, use rootless modes or a brokered, audited interface
  rather than direct `docker`/`lxd` group access.
- Protect `/etc/shadow` with strong hashing so an offline leak isn't trivially cracked.
