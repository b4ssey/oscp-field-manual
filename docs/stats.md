# Aggregate Statistics

Across **39 lab hosts** (37 Linux, 2 Windows). A single host usually exhibits more than one
technique, so category counts overlap and are not meant to sum to 39. Numbers are
approximate groupings by dominant vector and are intended to show *breadth*, not to
fingerprint any specific target. No host names, flags, or solutions are included.

## Hosts by platform

| Platform | Hosts |
|---|---:|
| Linux | 37 |
| Windows | 2 |
| **Total** | **39** |

## Initial access — dominant vector

| Vector | Approx. hosts |
|---|---:|
| Known-CVE RCE in a web app / service | 20 |
| Default / weak / reused credentials | 11 |
| File-upload restriction bypass | 7 |
| Local / Remote File Inclusion (LFI/RFI) | 6 |
| Exposed unauthenticated service | 4 |
| Command injection | 3 |
| Information disclosure (`.git`, FTP, logs, config) | 3 |
| SQL injection | 2 |
| Insecure deserialization | 2 |

## Privilege escalation — dominant vector

| Vector | Approx. hosts |
|---|---:|
| `sudo` misconfiguration (GTFOBins-style) | 12 |
| Credential harvesting & reuse | 6 |
| Writable service unit / scheduled script | 6 |
| SUID / SGID binary abuse | 4 |
| Cron / scheduled-task injection | 4 |
| SSH private-key recovery | 3 |
| Writable sensitive file (`/etc/passwd`, sudoers) | 2 |
| Linux capabilities (`cap_setuid`) | 1 |
| Supplementary-group abuse (`disk` → `debugfs`) | 1 |
| Internal-service pivot (tunnelled) | 1 |
| Windows token privileges (`SeImpersonate` → potato) | 1 |
| Service already running as root/SYSTEM (no escalation needed) | 5 |

## Cross-cutting themes

- **Credential reuse** was the highest-leverage habit: secrets found in one place
  (config, DB, logs, memory, mail) repeatedly unlocked another user or root.
- **Least privilege on service accounts** would have blunted the largest category: in ~5
  hosts the initial RCE landed directly as root/SYSTEM purely because the service was
  over-privileged.
- **Patch management** alone neutralises the ~20 known-CVE footholds.
- **Verify-before-fire** (benign file read / out-of-band callback) saved the most time and
  separated "exploit failed" from "shell/routing failed."
