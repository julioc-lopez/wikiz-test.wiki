
Junk diagram
```mermaid
sequenceDiagram
    participant W as Snapshot Writer
    participant S as Storage
    participant M as Maintenance
    participant M2 as Maintenance 2

    Note left of W: C1 was only referenced by S1
    W->>S: Delete S1
    S->>+M2: Read indexes
    M->>S: Commit: Delete C1
    S->>+W: Read content indexes
%%    S->>+M: Read content indexes
    Note left of W: C1 is re-referenced by S2
    W->>W: Re-create C1 locally
    M2->>M2: Delete C1 locally
    Note right of M2: C1's deletion timestamp after C1 is re-created by SW
    W->>-S: Publish index and commit S2
    M2->>-S: Publish index and commit
%%    M->>-S: Publish index and commit
```
