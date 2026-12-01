# Initial Access — Exposed Unauthenticated Services

Observed on ~4 hosts. A backend service that should never face untrusted clients was
reachable without authentication and offered command execution by design or by flaw: an
in-memory data store, a database, a web terminal, and a message bus.

## The pattern

- **Unauthenticated in-memory store (Redis-style).** Loaded a custom cross-compiled module
  to execute arbitrary commands — a worked example of
  [exploit development](../privilege-escalation/suid-sgid.md) (cross-compiling a payload to
  match the target).
- **Database with default/blank auth.** Authenticated to the DB and used a built-in
  "execute program / copy from program" feature to run OS commands as the service account.
- **Exposed web terminal.** A `ttyd`-style service presented an interactive browser shell
  directly — instant foothold, no exploit.
- **Message bus / remoting on non-standard ports.** A pre-auth RCE in the bus protocol
  yielded root directly.

## Lesson learned

Non-standard high ports (`4505/4506`, `5437`, `8338`, remoting ports) are often the
intended path. Identify the service by protocol, not just by port number, and research it
by name.

## Root cause

Services bound to all interfaces with authentication disabled or defaulted, exposed beyond
their trust boundary, frequently running as a high-privileged account.

## Defensive remediation

- **Bind to localhost / private interfaces**; never expose data stores, buses, or terminals
  to untrusted networks. Enforce with host and network firewalls.
- **Require authentication** on every service, including internal ones (no "trusted LAN"
  assumptions); disable dangerous features (program execution, module loading) where unused.
- **Least privilege** for service accounts so execution isn't automatically root.
- **Segment** backend services into networks the perimeter cannot reach, gated by VPN/mTLS.
- **Inventory listening ports** continuously and alert on new/unexpected exposure.
