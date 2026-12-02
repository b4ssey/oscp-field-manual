# Credential Harvesting & Reuse

The most productive escalation across the whole set (~6 roots, plus most lateral movement).
Secrets left on the box, reused against root or another user.

## Where to look

```bash
# app configs
cat /var/www/**/{config,database,connect}.php .env wp-config.php 2>/dev/null
# mail spools — plaintext passwords and admin notes
cat /var/mail/* /var/spool/mail/* 2>/dev/null
# history, keys, and git (even deleted secrets)
cat ~/.bash_history; ls -la ~/.ssh; git -C /path log -p 2>/dev/null
```

Fuller checklist of where secrets hide:
[HackTricks — Linux Privilege Escalation](https://book.hacktricks.wiki/en/linux-hardening/privilege-escalation/index.html).

Also hit: service/embedded DBs (a root password in an SMTP property), backup logs (a root
password printed in a processing warning), process memory (`gcore` on a password manager),
and **free-text DB fields** — notes/comment/reason columns where admins hide passwords.

## What makes it pay off

```bash
su root                               # try everything, everywhere
ssh user@$TARGET
# decode layered obfuscation before assuming it's a hash:
echo 'Vm0wd2Qy...' | base64 -d | base64 -d
```

The habit: one loot file per box, and **every credential tried against every service and
every user**. Reuse, not cracking, is usually the win.

## Root cause & fix

Plaintext secrets at rest (disk, DB, logs, memory) plus password reuse across accounts.

**Fix (blue team):** no plaintext secrets — use a vault; unique credentials per
service/account; lock down config/mail/backup permissions; keep secrets off command lines
(`hidepid`); strong hashing; rotate anything exposed.
