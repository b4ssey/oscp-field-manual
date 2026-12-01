# OSCP Field Manual

I'm **Ekemini** (`boaz` when I'm on a box). This is my working playbook, built the hard way
across **38 lab hosts** — Linux and Windows — on the road to the OffSec **OSCP**.

It is not a pile of walkthroughs. It's how *I* approach a box, cut down to the commands and
decisions that actually moved me forward, organised by vulnerability class and kept
deliberately compact. I wrote it to pass the exam with it open — and to show, honestly,
how I work.

!!! note "Scope & ethics"
    Everything here was done in isolated, authorised lab environments against intentionally
    vulnerable targets. No box names, flags, hashes, credentials, or step-by-step solutions
    for any specific machine. Commands use placeholders (`TARGET`, `KALI`, `PORT`) and are
    general technique — the kind you'll find on GTFOBins or HackTricks.

## Start here

- **[The Playbook](playbook.md)** — my whole process on one page. The thing I keep open.
- **[Methodology](methodology/01-recon-enumeration.md)** — the same process in depth,
  phase by phase (recon → web → shell → privesc).
- **[Techniques](techniques/initial-access/known-cve-rce.md)** — one page per bug class,
  with the command template and the fix.
- **[Statistics](stats.md)** — what actually came up, across all 38 boxes.

## How I work (the short version)

```text
autorecon  →  map vhost in /etc/hosts  →  ID exact version  →  find the PoC
   →  deliver RCE  →  catch with `rlwrap -r nc -nlvp PORT`  →  stabilise
   →  linpeas / sudo -l / SUID / getcap / pspy  →  GTFOBins  →  john the loot  →  flag
```

## What kept working

Counts are across all 38 hosts; a box usually has more than one, so these don't sum to 38.
Full breakdown on the [Statistics](stats.md) page.

| Initial access | Hosts | | Privilege escalation | Hosts |
|---|---:|---|---|---:|
| Known-CVE RCE | ~20 | | `sudo` misconfig | ~12 |
| Default / weak creds | ~11 | | Credential reuse | ~6 |
| File-upload bypass | ~7 | | Writable service / script | ~6 |
| LFI / RFI | ~6 | | SUID / SGID | ~4 |
| Exposed service | ~4 | | Cron / scheduled | ~4 |
| Command injection | ~3 | | SSH key recovery | ~3 |
| Info disclosure | ~3 | | Capabilities / group / writable file | ~4 |
| SQLi · deserialization | ~2·2 | | Service ran as root (direct) | ~5 |

## Skills

Offensive Security · Penetration Testing · Vulnerability Assessment · Application Security ·
Linux · Windows · OWASP Top 10 · Exploit Development · Privilege Escalation · Bash · Python

*— boaz*
