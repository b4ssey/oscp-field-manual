# Initial Access — File-Upload Restriction Bypass

Observed on ~7 hosts. An authenticated (or unauthenticated) upload feature that was meant
to accept images/documents was coerced into accepting and executing server-side code.

## Bypass techniques used

- **Magic-byte spoofing.** Prepend a valid file signature to a web shell so content checks
  pass while the server still executes the real extension:
  - PNG → `\x89PNG`
  - GIF → `GIF89a`
  - JPEG → `\xFF\xD8\xFF`
- **Alternate executable extensions** where `.php` is blocked: `.phtml`, `.php5`, etc.
- **Archive extraction abuse.** Upload a crafted ZIP that extracts a shell into a
  web-reachable path, or combine with a wrapper (see below).
- **`zip://` / PHP wrapper execution.** When an upload directory blocks direct execution,
  reference a shell packaged inside an uploaded archive via the `zip://` wrapper through an
  LFI entry point. (Overlaps with [LFI/RFI](file-inclusion-lfi-rfi.md).)
- **Intercept-and-modify** the request in a proxy to target the real web root directly.

## Lesson learned

Read the application's own upload-handling source first (e.g. via an LFI + PHP filter
source dump). Knowing *exactly* how the file is renamed, stored, and whether it is scrubbed
turns guesswork into a one-shot payload.

## Root cause

Upload validation based on client-controlled signals (extension, `Content-Type`, magic
bytes) rather than server-side guarantees, combined with an upload directory from which the
web server will execute scripts.

## Defensive remediation

- **Validate server-side by decoding/parsing**, not by trusting the extension or MIME.
- **Store uploads outside the web root**, or on storage that cannot execute code; serve
  them through a handler that sets a non-executable content type.
- **Randomise stored filenames** and strip/deny dangerous extensions with an allow-list.
- **Disable script execution** in upload directories (web-server config: no PHP handler).
- **Re-encode images** server-side (which destroys embedded payloads) and scan archives;
  never extract untrusted archives into web-reachable locations.
