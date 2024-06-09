# HKDF-Based Password Hashing

```mermaid
---
title: Node
---

flowchart
    pk[Primary Repo Key] --> hkdf1[[HKDF 1]] --> pwk[Password Hashing Key]
    phpurp([User Password Hashing Purpose]) --> hkdf1
    rng[[RNG]] --> salt(salt)
```