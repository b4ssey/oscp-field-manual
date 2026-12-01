# Windows Techniques

The lab set in this manual is predominantly Linux; Windows coverage is noted here and will
grow. The Windows host worked demonstrates a theme that also recurs on Linux: a
high-privilege service account turns a single flaw into full compromise with no escalation.

## Observed: unauthenticated deserialization → SYSTEM

- An exposed **.NET remoting** service on a non-standard TCP port accepted untrusted
  serialized data. A public exploit delivered a gadget that executed on deserialize.
- Because the service ran as **`NT AUTHORITY\SYSTEM`**, this was immediate full compromise —
  no lateral movement or privilege escalation required.

See [insecure deserialization](../initial-access/deserialization.md) for the generic pattern
and remediation.

## Lesson learned

Benign-looking scan noise can be a distraction. In one full-port scan, repeated nmap timing
warnings (`adjust_timeouts2 ... Ignoring time`) under fluctuating VPN latency cluttered the
output but were harmless — the scan completed with full coverage and needed no re-tune.
Distinguish cosmetic tooling warnings from real failures before restarting work.

## Core Windows privilege-escalation checklist (reference)

```powershell
whoami /priv                 # SeImpersonate/SeAssignPrimaryToken → potato family
whoami /groups
systeminfo                   # patch level → kernel-exploit candidates
cmdkey /list                 # stored credentials
```

- `SeImpersonate`/`SeAssignPrimaryToken` → PrintSpoofer / Potato.
- Unquoted service paths and weak service/file ACLs (`accesschk`).
- AlwaysInstallElevated, stored credentials (registry, DPAPI).
- Scheduled tasks and writable binaries run by higher-privileged accounts.
- Run [winPEAS](https://github.com/peass-ng/PEASS-ng) as the sweep.

## Defensive remediation (Windows-specific)

- **Run services under least-privilege, purpose-scoped accounts** — never SYSTEM unless
  unavoidable; prefer virtual/gMSA accounts.
- Patch, and don't expose remoting/management ports to untrusted networks.
- Tighten service and file ACLs; quote service paths; disable AlwaysInstallElevated.
- Credential hygiene (LAPS for local admin, no stored plaintext secrets).

*— boaz*
