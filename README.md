# OSCP Field Manual

My working playbook for the OffSec **OSCP** — how I approach a box, built across 38 lab
hosts and cut to the commands and decisions that move things forward.

📖 **Read it as a site:** <https://b4ssey.github.io/oscp-field-manual/>

```text
autorecon  →  map vhost in /etc/hosts  →  ID exact version  →  find the PoC
   →  deliver RCE  →  catch with `rlwrap -r nc -nlvp $PORT`  →  stabilise
   →  linpeas / sudo -l / SUID / getcap / pspy  →  GTFOBins  →  john the loot  →  flag
```

- **[The Playbook](docs/playbook.md)** — the whole process on one page.
- **[Methodology](docs/methodology/01-recon-enumeration.md)** — phase by phase.
- **[Techniques](docs/techniques/)** — one page per bug class: command + fix.

> Authorised lab targets only. No box names, CVEs, IPs, credentials, or flags — general
> technique, placeholders throughout (`$TARGET`, `$KALI`, `$PORT`).

*— boaz*
