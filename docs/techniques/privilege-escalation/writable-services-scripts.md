# Privilege Escalation — Writable Services, Units & Scripts

Observed on ~6 hosts. A file executed with root privileges — a systemd unit, an
application file invoked via sudo, or a service script — was writable by the
low-privilege user.

## Patterns exploited

- **Writable systemd unit.** A root-owned `.service` file was user-writable; its
  `ExecStart` was repointed at an attacker script, then `daemon-reload` + `restart`
  (permitted via restricted sudo) ran it as root. This worked *even though direct shell
  spawns were blacklisted in sudo* — the unit was the way around the blacklist.
- **Writable app invoked by sudo.** A Flask app, a Ruby script, or a `Makefile` that root
  ran (directly or via `sudo make install` / a wrapper) was editable by the user and
  modified to execute a root shell.
- **Writable scheduled script.** Covered in
  [cron & scheduled tasks](cron-scheduled-tasks.md) — same root cause, different trigger.

## Lesson learned

When sudo blocks direct shells but permits reloading/restarting a service, check whether
the **unit file or its target script is writable**. Controlling what a privileged service
executes is equivalent to a root shell and sidesteps shell blacklists cleanly.

## Root cause

Root-executed files (units, scripts, manifests, application code) with write permissions
granted to lower-privileged users or service accounts.

## Defensive remediation

- **Tighten ownership/permissions:** unit files, service scripts, and any root-invoked
  application files must be root-owned and non-writable by anyone else (`0644` / `0755`,
  root:root).
- **Separate sudo reload rights from write access** — if a user may restart a service,
  they must not be able to edit what it runs.
- **File-integrity monitoring** on `/etc/systemd/system`, service scripts, and app entry
  points; alert on modification.
- Validate unit `ExecStart` targets and run services under dedicated least-privilege users.
