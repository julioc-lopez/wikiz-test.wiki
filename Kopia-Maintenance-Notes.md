Suppose that concurrent "Maintenance" executions were allowed. Could _"double deletion"_ in snapshot GC cause issues with a competing _"content repair"_ from a snapshot creation?

In the scenario below, content `C1` would be marked as deleted even after the Snapshot Writer has repaired `C1`.
Note that in the current implementation, this _should_ not happen, as only a single Maintenance process is allowed, and mutual exclusion is enforced through separate mechanisms. Can this situation occur with non-concurrent (sequential) Maintenance processes?

The blob id for the deleted content could be preserved in the content index, and it could be used later for consistency checks when coalescing content entries in the index. If the blob id of a content deletion does not match the blob id of the immediately preceding create, then prevent the removal of the content entry.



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
    M2->>M2: Delete C1 locally
    Note right of M2: C1's deletion timestamp is after it was<br/>recreated by the Snapshot Writer
    W->>-S: Re-create C1 and commit S2
    Note left of W: C1 is re-referenced by S2
    M2->>-S: Publish index and commit
%%    M->>-S: Publish index and commit
```

---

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
