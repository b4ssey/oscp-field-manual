# Linux Capabilities

Capabilities split root's power into pieces that can be granted to one binary — and the
binary keeps no SUID bit, so it's easy to miss. Enumerate it as its own step. 1 box.

```bash
getcap -r / 2>/dev/null
```

## The one I hit: `cap_setuid` on an interpreter

A Python binary carried `cap_setuid+ep`, so it could set UID 0 and drop me a root shell
([GTFOBins](https://gtfobins.github.io/) *Capabilities*):

```bash
# /usr/bin/python3.x = cap_setuid+ep
./python3 -c 'import os; os.setuid(0); os.system("/bin/sh")'
```

Others worth checking for: `cap_setgid`, `cap_dac_read_search` (arbitrary file read),
`cap_dac_override`, `cap_sys_admin`.

## Root cause & fix

A powerful capability on a scriptable, general-purpose binary (interpreter, network tool) =
unrestricted privilege.

**Fix (blue team):** never grant capabilities to interpreters; give the minimum capability
only to a small, purpose-built helper; audit with `getcap -r /`; FIM on capability changes.

*— boaz*
