# Privilege Escalation — SUID / SGID Binary Abuse

Observed on ~4 hosts. A binary with the SUID bit set runs as its owner (often root); if the
binary can execute commands, read/write arbitrary files, or load attacker-controlled code,
that privilege is borrowed.

## Patterns exploited

- **GTFOBins SUID escapes.** Standard binaries left SUID-root:
  - `find` → `find . -exec /bin/sh -p \; -quit`
  - `strace` → spawn a shell under trace
  - a language interpreter (`php`) with SUID → `-r` one-liner to run `id`/shell as root
- **Custom SUID binary → shared-object hijack.** A bespoke root-owned SUID binary loaded a
  shared library from a user-writable path and called a named init symbol. Running
  `strings` on it early exposed the external `.so` path and the entry-point symbol; a
  minimal malicious shared object at that path, exporting that symbol, executed as root.

## Lessons learned

- Always enumerate SUID/SGID early: `find / -perm -4000 -type f 2>/dev/null`.
- For **unknown/custom** binaries, run `strings` immediately — custom library paths and
  symbol names are the fast path, and avoid wasting time guessing standard vectors.
- Use the `-p` flag where relevant to preserve privileges in the spawned shell.

## Root cause

Unnecessary SUID/SGID bits on capable binaries, or SUID programs that trust
attacker-controllable inputs (writable library search paths, relative paths).

## Defensive remediation

- **Remove SUID/SGID** from anything that doesn't strictly need it; audit regularly
  (`find / -perm -4000`).
- For binaries that must be privileged, **prefer Linux capabilities** scoped to the exact
  need over a blanket SUID bit.
- **Pin library paths** (full paths, `RUNPATH` hardening) so SUID binaries can't load from
  user-writable directories; never place writable dirs on the library search path.
- Build privileged helpers minimally, with no shell-exec or arbitrary file access.
- Monitor for new SUID files appearing on hosts (file-integrity monitoring).
