# Privilege Escalation — sudo Misconfiguration

The single most common root path in the lab set (~12 hosts). `sudo -l` revealed a command
the low-privilege user could run as root, and that command could be coerced into executing
an arbitrary shell or writing arbitrary files.

## Patterns exploited

- **GTFOBins-style binaries** allowed via sudo: `env`, `tar`, `apt-get`, `composer`,
  `service`, `make`, `systemctl`, `gcore`, and others. Each has a documented escape:
  - `env` → `sudo env /bin/sh`
  - `tar` → checkpoint/wildcard action to run a command
  - `apt-get` → `Pre-Invoke` config hook
  - `service` / path traversal → spawn `/bin/sh`
  - `systemctl status` → escape the `less` pager into a shell
  - `gcore` → dump a privileged process's memory to recover secrets
  - `composer` / `make` → run a script step from an attacker-writable manifest/Makefile
- **Writable target + sudo-run script.** Where sudo allowed running a *specific script or
  manifest that the user could edit* (`app.rb`, `composer.json`, a `Makefile`), the script
  was modified to spawn a root shell. (Overlaps with
  [writable services & scripts](writable-services-scripts.md).)
- **Restricted sudo, bypassed indirectly.** When direct shell spawns were blacklisted
  (`!/bin/bash`, `!/bin/sh`), a permitted `systemctl daemon-reload`/`restart` on a writable
  unit still achieved execution.
- **Full privileges.** Some hosts simply granted `(ALL) ALL` or `sudo /bin/bash`.

## Root cause

Over-broad sudoers entries: dangerous binaries, scripts the invoking user can modify, or
blanket `ALL` grants — violating least privilege.

## Defensive remediation

- **Grant the narrowest command possible**, never a GTFOBins-listed binary, and never a
  script/manifest writable by the invoking user.
- **Audit sudoers against GTFOBins**; prefer purpose-built, non-interactive wrapper scripts
  owned by root with no shell-escape surface.
- Use `NOEXEC`, `secure_path`, and avoid wildcards in sudoers.
- **Log and alert** on sudo use; review `sudo -l` output as part of host hardening.
- Remove blanket `(ALL) ALL` grants from service and application users entirely.
