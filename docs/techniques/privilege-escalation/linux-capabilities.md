# Privilege Escalation — Linux Capabilities

Observed on 1 host. Linux capabilities split root's power into units that can be granted to
a single binary. A capability on the wrong binary is equivalent to root.

## Pattern exploited

- **`cap_setuid` on a language interpreter.** A Python interpreter carried `cap_setuid+ep`,
  letting it call `setuid(0)` and then execute a shell as root:

  ```bash
  getcap -r / 2>/dev/null                       # enumerate capabilities
  # interpreter with cap_setuid → set uid 0, then spawn a shell (GTFOBins pattern)
  ```

Other high-risk capabilities to check for include `cap_setgid`, `cap_dac_read_search`
(arbitrary file read), `cap_dac_override`, and `cap_sys_admin`.

## Lesson learned

Capabilities are easy to miss because the binary has no SUID bit. Enumerate them
explicitly with `getcap -r /` as a distinct step from the SUID sweep.

## Root cause

A powerful capability granted to a general-purpose, scriptable binary (interpreters,
network tools) instead of a narrowly scoped program — effectively unrestricted privilege.

## Defensive remediation

- **Never grant capabilities to interpreters or multi-purpose tools.** If a program needs
  elevated power, give it the *minimum* capability and only if it cannot be scripted into a
  shell.
- **Audit regularly:** `getcap -r / ` as part of host hardening; remove anything
  unexplained.
- Prefer a small, purpose-built helper (reviewed, no shell surface) over adding a
  capability to something like `python`.
- File-integrity monitoring to detect new capabilities being set.
