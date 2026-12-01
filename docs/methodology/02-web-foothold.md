# Methodology — Web Foothold

> Placeholders: `TARGET` = target IP/host, `ATTACKER` = your listener IP.

Web applications were the most common entry point across the lab set. The workflow below
is the order that consistently converted a web service into a shell.

## 1. Identify and fingerprint

Pin down product **and exact version**, then decide the path:

- Known product + known version → search for a matching CVE / public exploit.
- Custom app → test it manually for the OWASP classes below.

## 2. Authentication

Try, in order:

1. **Default / documented credentials** (`admin:admin`, vendor defaults, demo accounts).
   This alone opened a large share of hosts.
2. **Credentials recovered elsewhere** (config files, databases, logs, FTP).
3. **Authentication bypass** — SQLi in the login form, logic flaws, mass-assignment of a
   privilege/confirmation field, or a public auth-bypass CVE.

## 3. From authenticated access to code execution

Once inside an admin panel, the common routes to RCE were:

- **File upload** — upload a web shell. When the extension/MIME is filtered, see
  [file-upload-bypass](../techniques/initial-access/file-upload-bypass.md) (magic bytes,
  double extensions, archive extraction, alternate PHP extensions).
- **Template / theme editors** — many CMSs let an admin edit server-side templates, which
  is code execution by design.
- **Built-in terminals / "run command" features** — admin consoles with a shell feature.
- **Authenticated RCE CVE** for the identified product.

## 4. Unauthenticated code execution

Where no login was needed:

- Injection classes: [SQLi](../techniques/initial-access/sql-injection.md),
  [command injection](../techniques/initial-access/command-injection.md),
  [LFI/RFI](../techniques/initial-access/file-inclusion-lfi-rfi.md),
  template/expression injection (OGNL, etc.).
- [Insecure deserialization](../techniques/initial-access/deserialization.md).
- A direct unauthenticated [CVE RCE](../techniques/initial-access/known-cve-rce.md).

## 5. Verify before you fire

A recurring, time-saving lesson:

- **Prove the vulnerability non-destructively first.** Read a benign file
  (`--read-file /etc/passwd`) or trigger an out-of-band callback (`wget` against your own
  HTTP server) *before* launching an interactive reverse shell. This separates "exploit
  failed" from "shell/routing failed."
- **Route the payload at the exact vulnerable endpoint**, not the site root. The homepage
  often only serves static frontend; the vulnerable function lives on a specific path.

## 6. Shell stabilisation

```bash
# upgrade to a PTY
python3 -c 'import pty; pty.spawn("/bin/bash")'   # fall back to python2 on old hosts
export TERM=xterm
# background (Ctrl-Z), then:
stty raw -echo; fg
```

- On minimal shells, `export HOME=/tmp` early to avoid wrapper crashes, and don't rely on
  non-standard utilities (`timeout`) that may be absent.
- Keep an `rlwrap` listener and an alternate port ready.
