```mermaid
sequenceDiagram
    participant Node1 as RGW Node 1
    participant CacheService1 as RGWSI_SysObj_Cache (Node 1)
    participant ChainedCache1 as RGWChainedCacheImpl (Node 1)
    participant NotifyService1 as Notification Service (Node 1)
    
    participant Node2 as RGW Node 2
    participant CacheService2 as RGWSI_SysObj_Cache (Node 2)
    participant ChainedCache2 as RGWChainedCacheImpl (Node 2)
    participant NotifyService2 as Notification Service (Node 2)

    Note over Node1: Cache Entry Created/Updated

    Node1->>CacheService1: Create/Update Cache Entry
    activate CacheService1

    CacheService1->>ChainedCache1: chain_cb(key, entry)
    activate ChainedCache1

    ChainedCache1->>NotifyService1: Distribute Cache Update
    activate NotifyService1

    NotifyService1-->>NotifyService2: Propagate Cache Update
    activate NotifyService2

    NotifyService2->>CacheService2: Trigger Cache Synchronization
    activate CacheService2

    CacheService2->>ChainedCache2: chain_cb(key, entry)
    activate ChainedCache2

    ChainedCache2->>ChainedCache2: Update Local Cache Entry
    
    alt Optional Expiry
        ChainedCache2->>ChainedCache2: Set Expiration Timestamp
    end

    deactivate ChainedCache2
    deactivate CacheService2
    deactivate NotifyService2
    deactivate NotifyService1
    deactivate ChainedCache1
    deactivate CacheService1

    Note over Node1,Node2: Cache Entry Synchronized Across Nodes
```
