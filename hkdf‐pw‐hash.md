# HKDF-Based Password Hashing

```mermaid
flowchart
    pk[Primary Repo Key 🔑] --> hkdf1[[HKDF 1]] --> pwk[Password Hashing Key 🔑] --> hkdf2[[HKDF 2]] --> puk[Per-User Key 🔑] --> hkdf3[[HKDF 3]] --> pwhash[/Password Hash\]
    phpurp(["Purpose: 'user password hashing'"]) --> hkdf1
    user("Purpose: user@host") --> hkdf2
    pw(User's password) --> hkdf3
    rng[[RNG]] --> salt[salt] --> hkdf3
```

---

# HKDF-Based Cache Encryption Key Derivation

```mermaid
flowchart
    pk[Primary Repo Key 🔑] --> hkdf1[[HKDF 1]] --> pucek[Global User Cache Encryption Key 🔑] --> hkdf2[[HKDF 2]] --> puk[/Per-User Envelope Encryption Key 🔑\] --> enc-client-secret[[AEAD Encrypt]] --> eccek[/salt2 + Encrypted Connection Cache Encryption Key\]
    phpurp(["Purpose: 'user cache encryption'"]) --> hkdf1
    user("Purpose: user@host") --> hkdf2
    rng[[RNG]] --> salt1[salt 1] --> hkdf2
    rng[[RNG]] --> salt2[salt 2] --> enc-client-secret
    ckey-gen[[Generate Key]] --> cache-enc-key["Connection Client Cache Encryption Key"] --> enc-client-secret

```