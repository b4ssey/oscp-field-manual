# OSCP Field Manual

I'm **Ekemini** (`boaz` on the box). This is my working playbook — how I approach a target,
built across **38 lab hosts** (Linux & Windows) on the way to the OffSec **OSCP**, cut down
to the commands and decisions that actually moved me forward.

📖 **Read it as a searchable site:** <https://b4ssey.github.io/oscp-field-manual/>

Not a pile of walkthroughs — it's organised by *vulnerability class*, kept compact, written
to keep open during the exam. Each page pairs the command template with the blue-team fix.

> **Scope & ethics.** Everything was done in isolated, authorised lab environments against
> intentionally vulnerable targets. No box names, flags, hashes, credentials, or
> step-by-step solutions for any specific machine. Commands use placeholders
> (`TARGET`, `KALI`, `PORT`) and are general technique — the kind on GTFOBins / HackTricks.

## How I work (short version)

```text
autorecon  →  map vhost in /etc/hosts  →  ID exact version  →  find the PoC
   →  deliver RCE  →  catch with `rlwrap -r nc -nlvp PORT`  →  stabilise
   →  linpeas / sudo -l / SUID / getcap / pspy  →  GTFOBins  →  john the loot  →  flag
```

## Start here

| | |
|---|---|
| **[The Playbook](docs/playbook.md)** | My whole process on one page. |
| **[Methodology](docs/methodology/01-recon-enumeration.md)** | In depth, phase by phase: recon → web → shell → privesc. |
| **[Techniques](docs/techniques/)** | One page per bug class: command template + fix. |
| **[Statistics](docs/stats.md)** | What actually came up across all 38 boxes. |

## What kept working

Counts across all 38 hosts; a box usually has more than one, so these don't sum to 38.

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

---
*For educational and defensive use. Techniques are general and must only be used against
systems you're authorised to test.*

*— boaz*
