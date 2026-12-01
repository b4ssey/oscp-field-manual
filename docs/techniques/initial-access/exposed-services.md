# Exposed Unauthenticated Services

A backend service that should never face untrusted clients, reachable without auth and
offering execution by design or flaw. ~4 boxes — an in-memory store, a database, a web
terminal, a message bus.

## The patterns

```bash
# in-memory store (Redis-style) → load a custom module for RCE
redis-cli -h $TARGET
# database with default/blank auth → OS command via a built-in feature
psql -h $TARGET -U postgres          # then COPY ... FROM PROGRAM 'cmd'
# exposed web terminal (ttyd-style) → interactive shell in the browser, no exploit
# message bus / remoting on odd ports → pre-auth RCE in the protocol
```

Non-standard high ports (`4505/4506`, `5437`, `8338`, remoting) are often the intended path —
identify by protocol, not just port number, and research it by name.

## Root cause & fix

Service bound to all interfaces with auth disabled/defaulted, exposed past its trust
boundary, often high-privileged.

**Fix (blue team):** bind to localhost/private interfaces; require auth on every service
incl. internal; disable dangerous features (program-exec, module-load); least-privilege
accounts; segment behind VPN/mTLS; inventory listening ports and alert on new exposure.

*— boaz*
