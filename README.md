# OSCP Field Manual

A technique-level playbook distilled from **38 compromised lab hosts** (Linux & Windows),
built end-to-end in preparation for the OffSec **OSCP** certification.

📖 **Read it as a searchable site:** <https://b4ssey.github.io/oscp-field-manual/>

This repository is deliberately **not** a collection of per-box walkthroughs. It is a
reusable methodology organised by *vulnerability class*, pairing each offensive technique
with the **root cause** and the **defensive remediation** that closes it. The goal is to
show the full loop: recon → exploitation → post-exploitation → *how you'd stop it*.

> **Scope & ethics.** Everything here was performed in isolated, authorised lab
> environments against intentionally vulnerable targets. No target names, flags, hashes,
> credentials, or step-by-step solutions for any specific machine are published. All
> commands use placeholder values (`TARGET`, `10.10.10.10`). See
> [`methodology`](docs/methodology/) for the generic process and [`techniques`](docs/techniques/)
> for the generic patterns.

---

## Why this exists

Working 38 hosts back to back, the same handful of patterns kept reappearing under
different packaging. A CMS with default credentials is the same finding whether it is one
product or another; a writable root cron job is the same finding regardless of the
language the script is written in. This manual captures those recurring patterns once,
cleanly, so they become a checklist rather than a rediscovery every time — and documents
the control that would have prevented each one.

## What's inside

| Section | Contents |
|---|---|
| [`methodology/`](docs/methodology/) | Repeatable recon, web-foothold, and post-exploitation checklists |
| [`techniques/initial-access/`](docs/techniques/initial-access/) | How the perimeter fell: CVE RCE, default creds, file upload, LFI/RFI, SQLi, command injection, deserialization, info disclosure |
| [`techniques/privilege-escalation/`](docs/techniques/privilege-escalation/) | How root/SYSTEM fell: sudo, SUID, cron, capabilities, credential reuse, writable units, group abuse |
| [`techniques/windows/`](docs/techniques/windows/) | Windows-specific notes |
| [`stats.md`](docs/stats.md) | Aggregate technique frequency across all hosts |

## Technique frequency at a glance

Counts are across all 38 hosts; a single host often exhibits more than one vector, so
totals are not mutually exclusive. Full breakdown in [`stats.md`](docs/stats.md).

**Initial access**

| Vector | Hosts |
|---|---:|
| Known-CVE RCE in a web app / service | ~20 |
| Default / weak / reused credentials | ~11 |
| File-upload restriction bypass | ~7 |
| Local / Remote File Inclusion (LFI/RFI) | ~6 |
| Exposed unauthenticated service | ~4 |
| Command injection | ~3 |
| Information disclosure (`.git`, FTP, logs, config) | ~3 |
| SQL injection | ~2 |
| Insecure deserialization | ~2 |

**Privilege escalation**

| Vector | Hosts |
|---|---:|
| `sudo` misconfiguration (GTFOBins-style) | ~12 |
| Credential harvesting & reuse | ~6 |
| Writable service unit / scheduled script | ~6 |
| SUID / SGID binary abuse | ~4 |
| Cron / scheduled-task injection | ~4 |
| SSH private-key recovery | ~3 |
| Writable sensitive file (`/etc/passwd`, sudoers) | ~2 |
| Linux capabilities (`cap_setuid`) | ~1 |
| Supplementary-group abuse (`disk` → `debugfs`) | ~1 |
| Internal-service pivot (tunnelled) | ~1 |
| Service already running as root (direct) | ~5 |

## Skills demonstrated

Offensive Security · Penetration Testing · Vulnerability Assessment · Application Security ·
Linux · Windows · OWASP Top 10 · Exploit Development · Privilege Escalation · Bash · Python

## Disclaimer

For educational and defensive purposes. Techniques are described generically and must only
be used against systems you are explicitly authorised to test.
