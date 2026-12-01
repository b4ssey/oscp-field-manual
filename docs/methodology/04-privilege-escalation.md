# 04 · Privilege Escalation

Low-priv shell in hand. This is the order I enumerate — cheapest and highest-hitting first.
Work it top to bottom; I rarely got past step 4 before finding the path.

> Placeholders: `$TARGET` = box, `$KALI` = my IP, `$PORT` = listener port.

## 1. Who am I, what can I already do?

```bash
id
sudo -l            # the single highest-value check — root on ~12 of my 39 boxes
groups             # unusual group (disk, docker, lxd, adm) is its own path
```

A binary in `sudo -l` → straight to [GTFOBins](https://gtfobins.github.io/). An unusual
group → [group abuse](../techniques/privilege-escalation/group-abuse.md).

## 2. Loot sweep (every user, every time)

Credential reuse was my most productive escalation. Check:

```bash
cat /var/www/**/{config,database,connect}.php .env wp-config.php 2>/dev/null
cat /var/mail/* /var/spool/mail/* 2>/dev/null       # plaintext passwords, admin notes
cat ~/.bash_history; ls -la ~/.ssh 2>/dev/null
```

Also: service/embedded DBs, backup logs, and **free-text DB fields** (notes/comment/reason
columns — admins hide passwords there). Decode layered obfuscation (e.g. double-Base64)
rather than assuming it's a hash. Everything found →
[credential harvesting](../techniques/privilege-escalation/credential-harvesting.md), and
try it against `su`, SSH, DB, and the app.

## 3. SUID / SGID and capabilities

```bash
find / -type f -perm -u=s 2>/dev/null     # SUID
getcap -r / 2>/dev/null                    # capabilities (cap_setuid on python, etc.)
```

Known binary → [GTFOBins](https://gtfobins.github.io/). **Unknown/custom binary → `strings`
it first** — custom SUID binaries exposed external library paths and symbol names that led
to a shared-object hijack. See [SUID/SGID](../techniques/privilege-escalation/suid-sgid.md).

## 4. The sweep + scheduled jobs

```bash
./linpeas.sh | tee linpeas.out            # https://github.com/peass-ng/PEASS-ng
timeout 90s ./pspy64                       # https://github.com/DominicBreuker/pspy
```

`pspy` (no root needed) catches root cron jobs, `mysqldump` with creds on the command line,
and services bound to `127.0.0.1`. Writable path referenced by a root job →
[cron/scheduled](../techniques/privilege-escalation/cron-scheduled-tasks.md) or
[writable services & scripts](../techniques/privilege-escalation/writable-services-scripts.md).

## 5. Writable sensitive files & local-only services

- World-writable `/etc/passwd`, writable `sudoers`, writable systemd unit →
  [writable sensitive files](../techniques/privilege-escalation/writable-sensitive-files.md).
- Root service on `127.0.0.1` only (invisible to `sudo -l` and the external scan) → tunnel
  out with [chisel](https://github.com/jpillora/chisel) and attack it locally. See
  [internal-service pivot](../techniques/privilege-escalation/internal-service-pivot.md).

## 6. Crack what you loot

```bash
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
# unshadow /etc/passwd /etc/shadow > unshadowed  (when you can read both)
```

## 7. Flag

```bash
cat /root/proof.txt
```

**Principle:** take the cleanest vector. If a root-run script is itself writable, append to
it directly — that beats fighting a restricted directory the job reads from.

*— boaz*
