# Initial Access — Insecure Deserialization

Observed on ~2 hosts (one Linux via a Python RPC service used for privilege escalation, one
Windows via a .NET remoting service for initial access). Untrusted serialized data was fed
to a deserializer that reconstructed attacker-controlled objects, leading to code execution.

## The pattern

- **.NET remoting / `BinaryFormatter`-style:** an exposed remoting service on a high TCP
  port accepted a serialized gadget that executed on deserialize. Because the service ran
  as `NT AUTHORITY\SYSTEM`, this was instant full compromise with no further escalation.
- **Python `pickle`:** a local RPC service running as root unpickled attacker input; a
  crafted object executed code, which was used to rewrite a privileged file and grant
  escalation. (See [writable sensitive files](../privilege-escalation/writable-sensitive-files.md).)

## Lesson learned

Unusual high ports running "remoting"/"RPC" services are worth identifying by protocol —
they are frequently the intended, highest-impact path, and the service account is often
heavily over-privileged.

## Root cause

Deserialization of untrusted input using an unsafe deserializer that can instantiate
arbitrary types / invoke magic methods, on a service exposed beyond its trust boundary.

## Defensive remediation

- **Never deserialize untrusted data** with unsafe formats (`pickle`,
  `BinaryFormatter`/`NetDataContractSerializer`, native Java serialization).
- Use **data-only formats** (JSON) with explicit schemas and type allow-lists; sign or MAC
  serialized blobs that must cross a boundary.
- **Don't expose RPC/remoting services** to untrusted networks; bind to localhost and
  gate behind authentication.
- **Least privilege:** the service account must not be SYSTEM/root.
- Patch frameworks that have introduced safe deserialization modes and enable them.
