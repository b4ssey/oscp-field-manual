# Initial Access — File Inclusion (LFI / RFI)

Observed on ~6 hosts. A parameter that controls which file the application loads was
abused to read sensitive files, disclose source code, or ultimately execute code.

## From inclusion to code execution

- **Source-code disclosure first.** Use a PHP filter wrapper to base64-dump application
  source before firing payloads:
  `php://filter/convert.base64-encode/resource=upload.php`. Reading the source revealed how
  uploads were packaged and whether files were scrubbed — which made the execution path
  obvious instead of guessed.
- **Credential/secret extraction.** LFI against config files and databases leaked
  plaintext service credentials that were then used to authenticate elsewhere.
- **`zip://` wrapper execution.** Point the inclusion at an uploaded ZIP and append the
  internal filename to execute a packaged shell when the upload dir blocks direct `.php`.
- **RFI.** Where remote includes were allowed, include an attacker-hosted payload directly.
- **Key planting.** LFI combined with a writable location was used to drop an SSH public
  key for a local user, converting file access into interactive access.

## Lesson learned

An LFI is not automatically RCE. Read the source to understand the app's own mechanisms
(upload naming, wrappers, auto-appended extensions) — the execution primitive usually
falls out of that understanding.

## Root cause

User-controlled input flowing into a file-system / include path without validation, often
with dangerous PHP wrappers and `allow_url_include` enabled.

## Defensive remediation

- **Never pass user input to include/file APIs.** Map requests to files via a fixed
  server-side allow-list of identifiers, not a path.
- **Canonicalise and confine** any unavoidable path handling to a known base directory;
  reject traversal sequences after normalisation.
- **Disable remote includes** (`allow_url_include=Off`) and restrict wrapper usage.
- **`open_basedir`** / equivalent jail so the app cannot read outside its own tree.
- Keep secrets out of web-reachable files; store credentials in a secrets manager.
