# OSCP Field Manual

My working playbook for the OffSec **OSCP** — how I approach a box, built across **38 lab
hosts** (Linux & Windows), organised by vulnerability class and kept compact.

📖 **Read it as a searchable site:** <https://b4ssey.github.io/oscp-field-manual/>

## How I work

```text
autorecon  →  map vhost in /etc/hosts  →  ID exact version  →  find the PoC
   →  deliver RCE  →  catch with `rlwrap -r nc -nlvp $PORT`  →  stabilise
   →  linpeas / sudo -l / SUID / getcap / pspy  →  GTFOBins  →  john the loot  →  flag
```

## Start here

| | |
|---|---|
| **[The Playbook](docs/playbook.md)** | The whole process on one page. |
| **[Methodology](docs/methodology/01-recon-enumeration.md)** | Phase by phase: recon → web → shell → privesc. |
| **[Techniques](docs/techniques/)** | One page per bug class: command + fix. |

## What kept working

Counts across all 38 hosts; a box usually has more than one.

| Initial access | Hosts | Privilege escalation | Hosts |
|---|---:|---|---:|
| Known-CVE RCE | ~20 | `sudo` misconfig | ~12 |
| Default / weak creds | ~11 | Credential reuse | ~6 |
| File-upload bypass | ~7 | Writable service / script | ~6 |
| LFI / RFI | ~6 | SUID / SGID | ~4 |
| Exposed service | ~4 | Cron / scheduled | ~4 |
| Command injection | ~3 | SSH key recovery | ~3 |
| Info disclosure | ~3 | Caps / group / writable file | ~4 |
| SQLi · deserialization | ~2 · 2 | Service ran as root (direct) | ~5 |

## Skills

Offensive Security · Penetration Testing · Vulnerability Assessment · Application Security ·
Linux · Windows · OWASP Top 10 · Exploit Development · Privilege Escalation · Bash · Python

> Authorised lab targets only. No box names, CVEs, IPs, credentials, or flags — general
> technique, placeholders throughout (`$TARGET`, `$KALI`, `$PORT`).

*— boaz*
