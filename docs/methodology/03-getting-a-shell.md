# 03 · Getting a Shell

Code execution isn't a shell yet. This is how I turn a payload into a stable session I can
actually work from.

> Placeholders: `$TARGET` = box, `$KALI` = my IP, `$PORT` = listener port.

## Catch it with `rlwrap`

My listener on every box. `rlwrap` gives the caught shell readline history and arrow keys,
which makes the next steps far less painful:

```bash
rlwrap -r nc -nlvp $PORT
```

**Rotate `$PORT`.** When a reverse shell doesn't call back, it's usually egress filtering,
not a broken exploit — I keep a couple of known-good outbound ports (`80`, `443`, `8080`)
in reserve and retry before abandoning a confirmed execution vector.

## Pick the payload

I build reverse shells from [revshells.com](https://www.revshells.com/) — it has the right
syntax per language/binary and handles URL-encoding for me. Keep a few variants ready
(`bash -i`, `python3`, `nc mkfifo`, `php`) because minimal targets won't have all of them.

## Stabilise the TTY

```bash
python3 -c 'import pty; pty.spawn("/bin/bash")'   # python2 on older/CentOS hosts
export TERM=xterm
export HOME=/tmp                                   # minimal shells crash without it
# background with Ctrl-Z, then:
stty raw -echo; fg
# press Enter
```

Gotchas I hit:

- `HOME` unset on `www-data` shells crashed `command-not-found` wrappers — export it early.
- Don't rely on non-standard utilities (`timeout`) that may be absent on the target.
- If `python3` is missing, fall back to `python2`; if both are gone, `script /dev/null -c bash`.

## First moves once stable

```bash
id; hostname; uname -a
cat /home/*/local.txt 2>/dev/null       # user flag
```

Then straight into enumeration → [Privilege Escalation](04-privilege-escalation.md).

→ next: [Privilege Escalation](04-privilege-escalation.md)

*— boaz*
