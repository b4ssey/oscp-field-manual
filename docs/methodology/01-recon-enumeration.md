# 01 · Recon & Enumeration

Enumeration decides the box. Across 39 hosts, almost every foothold came from something I
*found* here — a subdirectory, a forgotten `.git`, a service on a non-standard port, a
vhost on a TLS cert — not from a clever exploit later. So I spend real time here.

> Placeholders: `$TARGET` = box IP, `$KALI` = my `tun0` IP.

## My opening move: `autorecon`

`autorecon` is the first command I run on every box. It drives nmap across all ports and
kicks off per-service enumeration while I start reading.

```bash
autorecon $TARGET
```

Under the hood it runs a full, aggressive nmap — the shape I'd otherwise type by hand:

```bash
nmap -vv --reason -Pn -T4 -sV -sC --version-all -A --osscan-guess -p- $TARGET \
  -oN scans/_full_tcp.txt
```

**Always `-p-`.** Several footholds lived on non-standard ports — web apps on high ports,
databases shifted off their defaults, admin consoles on `8xxx`/`9xxx`. A top-1000 scan
would have missed them.

## Map the vhost immediately

Many apps only render (or only reveal the real site) under their hostname. The target IP
usually resolves to a `.offsec` / `.lab` name — add it before touching the web service:

```bash
echo "$TARGET  target.offsec" | sudo tee -a /etc/hosts
```

Check TLS certificates too — a hostname in a cert (`teams.something.tld`) can expose a
whole second application once it's in `/etc/hosts`.

## Triage what's open

- **HTTP/S** → [web foothold](02-web-foothold.md). Fingerprint product **and exact
  version**.
- **FTP** → always try anonymous; pull logs/configs; switch to **passive** if transfers
  stall behind NAT.
- **Databases** (MySQL/PostgreSQL/Redis) → test default/blank creds; exposed stores led
  straight to RCE or credential recovery more than once.
- **RPC / message queues / remoting** on odd high ports (`4505/4506`, `17001`, RPC) → look
  them up by name. They're often the intended path.

## Habits that saved me time

- **Never stop at the default landing page.** A stock "It works!" page repeatedly hid a
  real app under a subdirectory — always directory-bust.
- **Save everything** (`-oA` / autorecon's output tree). You will re-read scans.
- **One loot file per box.** Every credential and hash goes in it, and gets tried
  everywhere. Reuse was my most productive pattern across the whole set.
- **Don't chase cosmetic scan noise.** A full-port scan once spat repeated nmap timing
  warnings (`adjust_timeouts2 ... Ignoring time`) under VPN latency — harmless; the scan
  still completed with full coverage. Tell cosmetic tooling warnings apart from real
  failures before restarting anything.

→ next: [Web Foothold](02-web-foothold.md)

*— boaz*
