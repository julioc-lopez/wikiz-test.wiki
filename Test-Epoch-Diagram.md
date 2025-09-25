# Epoch Advancement

```mermaid
sequenceDiagram
    participant W1 as Snapshot Writer 1
    participant S@{ "type" : "database" }
    participant S as Storage
    participant W2 as Snapshot Writer 2
%%    participant M as Maintenance

    autonumber
    W2->>+S: IndexSet read
    S->>-W2: IndexSet response (epoch: i-1)
    Note right of W2: Sees (previous) epoch i-1

    Note left of W1: Create snapshot
    W1->>S: Write epoch blob (epoch i)
    W1->>S: Write index blob (epoch i)

    Note over W1,W2: An hour later ...

    W2->>+S: IndexSet read (start check)
    S->>-W2: IndexSet response (end check)
    Note right of W2: Guaranteed to see (at least) epoch i

%%    S->>+W: Read content indexes
%%    S->>+M: Read content indexes
%%    M2->>M2: Delete C1 locally

%%    W->>-S: Re-create C1 and commit S2
%%    Note left of W: C1 is re-referenced by S2
%%    M2->>-S: Publish index and commit
%%    M->>-S: Publish index and commit

```

- Q: Could a well-behaved[^1] third  client (`C3`) create a new epoch (`i+1`) "too soon"?
- Q: When the check finishes after `E_c_end` (using local time), is the check retried? are writes halted?


[^1]: A well-behaved client that is following the "Epoch Advancement Protocol"