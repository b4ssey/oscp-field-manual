# Initial Access — Default, Weak & Reused Credentials

Observed on ~11 hosts. The least glamorous and most reliable foothold: an administrative
interface left on a documented default (`admin:admin`, vendor defaults, demo accounts) or
an unconfigured setup wizard that let an attacker *create* the first admin.

## The pattern

1. Identify the product and look up its documented default credentials.
2. Try defaults on every login surface (web admin, DB, file managers, dashboards).
3. If the app is **unconfigured**, use the first-run/setup wizard to provision an admin.
4. From admin access, escalate to RCE via the app's own features (see
   [file upload](file-upload-bypass.md), template editors, authenticated-RCE CVEs).

## Variants seen

- Vendor default admin credentials never changed.
- Demo/sample accounts shipped with the application left enabled.
- A fresh install exposing its setup wizard to the network (attacker becomes admin).
- Credentials recovered from one component **reused** to log into another (and later into
  `root` — see [credential harvesting](../privilege-escalation/credential-harvesting.md)).

## Root cause

Software shipped with well-known default credentials or an open first-run state, deployed
without a hardening step; plus password reuse across services and accounts.

## Defensive remediation

- **Force credential change on first use**; block known-default passwords at the app level.
- **Gate setup/installer flows** — they must not be reachable once provisioned, and never
  from an untrusted network.
- **Unique credentials per service**; no reuse between app, database, and OS accounts.
- **MFA** on administrative interfaces.
- **Monitoring:** alert on logins using default/service account names and on first-run
  wizard access post-deployment.
- Enforce via configuration management so every deployment is hardened identically.
