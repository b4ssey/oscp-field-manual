# Initial Access — Information Disclosure

Observed on ~3 hosts. No exploit needed — the foothold came from data the target handed
over for free: an exposed source repository, anonymous file access, and verbose logs.

## Sources that paid off

- **Exposed `.git` directory.** Dumped the repository, reconstructed history, and recovered
  database credentials from committed files. Even **deleted** secrets were recoverable from
  Git objects (`git log`/`git show` on an exfiltrated `.git`).
- **Anonymous FTP.** Retrieved log files that exposed a sensitive application endpoint,
  which in turn leaked SSH credentials.
- **Verbose logs / config files.** A backup log inadvertently printed a root password in a
  processing warning; application config files held plaintext DB and service credentials.

## Lessons learned

- Compress and exfiltrate large artefacts (e.g. a `.git` dir via Python's `zipfile`) for
  robust **offline** analysis rather than grepping through a fragile reverse shell.
- Treat every recovered string as a candidate credential and try it everywhere — these
  disclosures repeatedly chained into both lateral movement and root.

## Root cause

Sensitive artefacts (VCS metadata, logs, backups, config) left web-reachable or
anonymously accessible, and secrets stored in plaintext inside them.

## Defensive remediation

- **Keep VCS metadata out of web roots**; block `/.git` at the server and deploy from
  build artefacts, not working trees.
- **Disable anonymous FTP** (and prefer SFTP); scope access tightly.
- **Scrub secrets from logs** and keep logs out of web-reachable paths; log at an
  appropriate verbosity in production.
- **No plaintext secrets at rest** — use a secrets manager and rotate anything exposed.
- **Secret-scanning** in CI and on deployed artefacts to catch committed credentials.
