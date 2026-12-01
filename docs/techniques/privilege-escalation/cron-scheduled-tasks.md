# Privilege Escalation — Cron & Scheduled-Task Injection

Observed on ~4 hosts. A task running on a schedule as a privileged user executed a script,
or processed files, that the low-privilege user could influence.

## Patterns exploited

- **Writable script run by root on a schedule.** A world-writable or user-writable script
  (`cleanup.sh`, a backup script, a build/log script) executed by root's cron; appending a
  reverse-shell payload to the script captured a root session on the next run.
- **Writable file consumed by a root job.** A scheduled job processed user-supplied files
  with a vulnerable tool, turning a file upload into root code execution via the tool's own
  vulnerability (e.g. a metadata-parsing CVE triggered on images dropped for processing).
- **Writable application file invoked by a scheduler.** A framework's scheduled entry point
  (a writable PHP console script) was hijacked for lateral movement, then combined with a
  separate vector for root.

## How it was found

Without sudo or credentials, process monitoring surfaced the jobs:

```bash
timeout 90s ./pspy64     # catches scheduled commands, cron, and credentialed dumps
```

## Lesson learned

Inspect the script and its target directory permissions directly. If the scheduled script
itself is writable, append to it — that is cleaner and more reliable than staging files
into a restricted directory the job reads from.

## Root cause

Privileged scheduled tasks executing or consuming artefacts that are writable by
lower-privileged users, or using vulnerable tooling on untrusted input.

## Defensive remediation

- **Lock down ownership and permissions** of every scheduled script and its directories —
  root-owned, `root`-writable only, never world- or service-writable.
- **Use absolute paths** and a controlled `PATH` in cron jobs; avoid wildcards on
  attacker-influenced directories.
- **Patch tools** used to process untrusted input, and run that processing as an
  unprivileged, sandboxed account.
- **Monitor** cron/systemd-timer definitions and alert on modifications (FIM).
- Avoid having privileged jobs touch user-writable content at all where possible.
