# HKDF-Based Password Hashing

```mermaid
---
title: Node
---

flowchart
    pk[Primary Repo Key] --> hkdf1[[HKDF 1]] --> pwk[Password Hashing Key] --> hkdf2[[HKDF 2]] --> puk[Per-User Key] --> hkdf3[[HKDF 3]] --> pwhash[/Password Hash\]
    phpurp([User Password Hashing Purpose]) --> hkdf1
    user(user@host) --> hkdf2
    pw(User's password) --> hkdf3
    rng[[RNG]] --> salt(salt) --> hkdf3
```