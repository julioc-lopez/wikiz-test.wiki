
Could "double deletion" in snapshot GC cause issues with a competing repair?

```mermaid
sequenceDiagram
    participant W as Snapshot Writer
    participant S as Storage
    participant M as Maintenance

    W->>S: Delete S_1
    M->>S: Delete C_1 (which was only referenced by S_1)
```