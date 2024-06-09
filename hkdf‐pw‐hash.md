# HKDF-Based Password Hashing

```mermaid
flowchart
    pk[Primary Repo Key] --> hkdf1[[HKDF 1]] --> pwk[Password Hashing Key] --> hkdf2[[HKDF 2]] --> puk[Per-User Key] --> hkdf3[[HKDF 3]] --> pwhash[/Password Hash\]
    phpurp(["Purpose: 'user password hashing'"]) --> hkdf1
    user("Purpose: user@host") --> hkdf2
    pw(User's password) --> hkdf3
    rng[[RNG]] --> salt(salt) --> hkdf3
```