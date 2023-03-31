```mermaid
classDiagram
    EncryptedRepositoryConfig *-- RepositoryConfig
    RepositoryConfig *-- ContentFormat
    RepositoryConfig *-- ObjectFormat
    RepositoryConfig o-- UpgradeLockIntent
    RepositoryConfig: []feature.Required RequiredFeatures
    class ContentFormat {
      String Hash
      String Encryption
      ...
    }
    ContentFormat *-- MutableParameters
    MutableParameters: int Version
    MutableParameters: int MaxPackSize
    MutableParameters: int IndexVersion
    MutableParameters: ...
    MutableParameters *-- epoch_Parameters
    class epoch_Parameters {
      bool Enabled
      time.Duration EpochRefreshFrequency
      int FullCheckpointFrequency
      int64 EpochAdvanceOnTotalSizeBytesThreshold
      ...
    }
    class UpgradeLockIntent {
      String OwnerID
      time.Time CreationTime
      time.Duration AdvanceNoticeDuration
      time.Duration IODrainTimeout
      time.Duration StatusPollInterval
      String Message
      time.Duration MaxPermittedClockDrift
    }

```