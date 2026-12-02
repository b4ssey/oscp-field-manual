# Default, Weak & Reused Credentials

The least glamorous, most reliable foothold — ~11 boxes. An admin panel on a documented
default, or an unconfigured setup wizard that lets an attacker *create* the first admin.

## What to try

```bash
# documented defaults, every login surface (web, DB, file managers, dashboards):
admin:admin   admin:password   root:root   <vendor defaults>   demo accounts
```

- **Unconfigured app?** Walk the first-run/setup wizard and provision a new admin.
- **Looted creds?** Reuse them here (and later against `su`/SSH — see
  [credential harvesting](../privilege-escalation/credential-harvesting.md)).

From admin, escalate to RCE via the app's own features: [file upload](file-upload-bypass.md),
template editors, or an authenticated-RCE CVE.

Brute only as a last resort, and narrowly:

```bash
hydra -l admin -P /usr/share/wordlists/rockyou.txt $TARGET http-post-form \
  "/login:user=^USER^&pass=^PASS^:Invalid"
```

Technique, tooling and wordlists:
[HackTricks — Brute Force](https://book.hacktricks.wiki/en/generic-methodologies-and-resources/brute-force.html).

## Root cause & fix

Software shipped with known defaults or an open first-run state, deployed without hardening;
plus password reuse.

**Fix (blue team):** force credential change on first use; block known-default passwords;
gate installer/setup flows after provisioning; unique creds per service; MFA on admin;
alert on default-account logins.
