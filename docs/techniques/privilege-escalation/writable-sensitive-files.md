# Privilege Escalation — Writable Sensitive Files

Observed on ~2 hosts. A security-critical system file was writable (directly, or indirectly
via another flaw), allowing the attacker to grant themselves root.

## Patterns exploited

- **World-writable `/etc/passwd`.** Appended a new entry with UID `0` and a known password
  hash, creating a second root-equivalent account, then switched to it.
- **Writable `sudoers` via another flaw.** A root-run service with a deserialization bug
  (see [deserialization](../initial-access/deserialization.md)) was used to overwrite
  `/etc/sudoers`, granting the attacker unrestricted sudo.

## Lesson learned

Check write access to the crown-jewel files early: `/etc/passwd`, `/etc/shadow`,
`/etc/sudoers`, `/etc/sudoers.d/*`, and anything root reads at boot. A single writable one
ends the engagement.

## Root cause

Incorrect permissions on critical system files, or a privileged process that can be coerced
into writing them — breaking the integrity guarantees the OS relies on.

## Defensive remediation

- **Enforce correct permissions:** `/etc/passwd` `0644 root:root`, `/etc/shadow`
  `0640 root:shadow`, `/etc/sudoers` `0440 root:root`; audit with configuration management.
- **File-integrity monitoring** on these files with alerting on any change.
- Run privileged services under least privilege and patch the flaws (deserialization,
  path traversal) that let them write where they shouldn't.
- Consider immutable attributes (`chattr +i`) and mandatory access control (SELinux /
  AppArmor) to constrain what even root services may write.
