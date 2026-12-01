# Methodology — Recon & Enumeration

> Placeholders: `TARGET` = target IP, `10.10.10.10` = example address, `tun0` = VPN interface.

Enumeration is the phase that decides the engagement. Across the lab set, nearly every
foothold came from something found in this phase rather than a clever exploit — a
subdirectory, a forgotten `.git`, a non-standard port, a virtual host on a TLS cert.

## 1. Full port sweep first

Never trust a top-1000 scan. Several footholds lived on non-standard ports (web apps on
high ports, databases on shifted ports, management consoles on `8xxx`/`9xxx`).

```bash
# Fast all-ports, then targeted service/version scan on what's open
nmap -p- --min-rate 2000 -T4 TARGET -oA scans/allports
nmap -sC -sV -p <open_ports> TARGET -oA scans/services
```

**Lesson learned:** a reverse-shell callback that fails on a custom port is often an
egress/routing problem, not a broken exploit. Keep a couple of known-good outbound ports
(80/443/8080) in reserve before abandoning a confirmed execution vector.

## 2. Web enumeration

For every HTTP/HTTPS service:

```bash
whatweb http://TARGET
gobuster dir -u http://TARGET -w <wordlist> -x php,txt,html,zip -t 50
```

- **Never stop at the default landing page.** A stock "It works!" / default page frequently
  masks a real application under a subdirectory. Always run directory discovery.
- **Inspect TLS certificates for virtual hosts.** A hostname in a cert (e.g.
  `teams.internal.tld`) can reveal an entirely different application once added to
  `/etc/hosts`.
- **Don't trust front-end links.** Hardcoded links sometimes point at external or wrong
  hosts; navigate directly to `TARGET:<port>/<path>`.
- Identify the exact **product and version** — then map it to known CVEs. Many footholds
  were simply "identify version → match the correct CVE." Verify the *patched-in* version
  boundary, not the release year.

## 3. Service enumeration (non-web)

- **FTP:** always try anonymous login; pull logs and config files. Switch to **passive**
  mode immediately if transfers stall behind NAT.
- **Databases (MySQL/PostgreSQL/Redis):** test default/blank credentials. Exposed data
  stores repeatedly led to code execution or credential recovery.
- **RPC / message queues / remoting services:** unusual high ports (`4505/4506`, `17001`,
  RPC endpoints) are worth researching by name — they are often the intended path.

## 4. Enumeration hygiene

- Save all scan output to files (`-oA`) — you will re-read them.
- Keep a per-host notes template (enumeration / website / shell / local exploits /
  post-exploitation / lessons) so nothing is lost between sessions.
- Record every credential and hash you find in one place; **credential reuse across
  services was one of the single most productive patterns** in the whole set.
