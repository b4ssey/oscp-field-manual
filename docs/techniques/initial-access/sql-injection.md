# Initial Access — SQL Injection

Observed on ~2 hosts: one as a login **authentication bypass** (also defeating a WAF), one
as an unauthenticated **data-extraction** flaw in a vulnerable plugin that leaked password
hashes for offline cracking and reuse.

## The pattern

- **Auth bypass:** injection in a login form to coerce a true condition. WAF filtering was
  bypassed using logical operators (`||`) and encoding to smuggle the payload past the
  filter; recovered values were Base64-encoded and decoded post-extraction.
- **Data extraction:** unauthenticated injection in a vulnerable component → dump user
  table → crack hashes offline → **reuse** the plaintext across FTP/SSH to land a shell.

## Lessons learned

- A WAF is a speed bump, not a fix — alternative operators, case/encoding tricks, and
  logic variations frequently get a working payload through.
- SQLi value is often *indirect*: the dumped hashes matter because of credential reuse, not
  because of the database itself. Always carry recovered creds to every other service.

## Root cause

User input concatenated into SQL statements instead of being passed as parameters;
compounded by recoverable password hashing and credential reuse.

## Defensive remediation

- **Parameterised queries / prepared statements everywhere** — the definitive fix. Use an
  ORM or bound parameters; never build SQL by string concatenation.
- **Least-privilege DB accounts**; the app account should not read unrelated tables or
  have file/admin privileges.
- **Strong, salted password hashing** (bcrypt/argon2) so a dump is not trivially cracked.
- **Defence in depth:** input validation and a WAF as supplementary layers, never the
  primary control.
- **Monitor** for injection signatures and anomalous query volume/errors.
