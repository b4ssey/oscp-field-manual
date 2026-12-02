# Insecure Deserialization

Untrusted serialized data fed to a deserializer that rebuilds attacker-controlled objects →
code execution. 2 boxes — a Python `pickle` RPC (used for privesc) and a .NET remoting
service (initial access, straight to SYSTEM).

## The pattern

- **.NET remoting / `BinaryFormatter`** on a high TCP port accepted a gadget that executed
  on deserialize. Service ran as `NT AUTHORITY\SYSTEM` → instant full compromise, no privesc.
- **Python `pickle`** — a root RPC service unpickled attacker input; a crafted object ran
  code, used to rewrite a privileged file
  ([writable sensitive files](../privilege-escalation/writable-sensitive-files.md)).

```python
# pickle RCE shape — __reduce__ runs on load
import pickle, os
class E:
    def __reduce__(self): return (os.system, ("id",))
payload = pickle.dumps(E())
```

Gadget chains per platform (.NET, Java, Python):
[PayloadsAllTheThings — Insecure Deserialization](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Insecure%20Deserialization).

Odd high ports labelled "remoting"/"RPC" are worth identifying by protocol — often the
highest-impact path, and the service account is usually over-privileged.

## Root cause & fix

Deserializing untrusted input with an unsafe deserializer, on a service exposed past its
trust boundary.

**Fix (blue team):** never deserialize untrusted data with `pickle`/`BinaryFormatter`/native
Java; use JSON with schemas + type allow-lists; sign/MAC blobs that must cross a boundary;
bind RPC to localhost + auth; least-privilege service account.
