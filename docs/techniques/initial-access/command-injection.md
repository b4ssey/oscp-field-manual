# Initial Access — Command Injection

Observed on ~3 hosts. User-controlled input reached an OS command or a library that shells
out, yielding direct code execution — in a configuration panel, a PDF-generation endpoint,
and a monitoring tool.

## The pattern

1. Find a feature that processes user input through a system command (file conversion, PDF
   rendering, network tools, config fields).
2. Inject shell metacharacters to append your own command.
3. Route the payload at the **exact backend endpoint** that invokes the vulnerable call —
   not the site root. In one case the homepage only served static frontend; the injection
   had to hit the specific generation endpoint where the vulnerable library was invoked.

## Lessons learned

- Confirm execution out-of-band (callback to your HTTP server) before a reverse shell.
- Library-level injection (e.g. a PDF toolkit invoked by the app) counts — fingerprint the
  components a feature uses, not just the app itself.

## Root cause

Unsanitised input concatenated into a shell command, or passed to a library that itself
shells out unsafely.

## Defensive remediation

- **Avoid shelling out.** Use native language APIs/libraries instead of invoking shell
  commands with user data.
- **If a command is unavoidable:** pass arguments as an array/exec-style call (no shell
  interpretation), with a strict allow-list of values — never string-concatenate input.
- **Drop privileges** for any helper process and sandbox it (seccomp/containers).
- **Patch vulnerable libraries** that shell out internally.
- **Monitor** for child-process spawns from web service accounts (`sh`, `bash`, `nc`).
