D2

```mermaid
sequenceDiagram
    participant W1 as Snapshot Writer 1
    participant S@{ "type" : "database" }
    participant S as Storage
    participant W2 as Snapshot Writer 2
%%    participant M as Maintenance


    W2->>+S: IndexSet read
    S->>-W2: IndexSet response (Epoch i-1)
    Note right of W2: Sees (previous) epoch i-1

    Note left of W1: Create snapshot
    W1->>S: Write epoch blob (Epoch i)
    W1->>S: Write index blob (Epoch i)

    Note over W1,W2: An hour later ...

    S->>+M2: Read indexes
    M->>S: Commit: Delete C1
    S->>+W: Read content indexes
%%    S->>+M: Read content indexes
%%    M2->>M2: Delete C1 locally

%%    W->>-S: Re-create C1 and commit S2
%%    Note left of W: C1 is re-referenced by S2
%%    M2->>-S: Publish index and commit
%%    M->>-S: Publish index and commit

```

Q: Could a third well-behaved [^3] client (`C3`) create a new epoch (`i+1`) "too soon"


[^3]: A well-behaved client that is following the "Epoch Advancement Protocol"