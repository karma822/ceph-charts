```mermaid  
sequenceDiagram
    participant Client
    participant RGWListBuckets
    participant RGWDriver
    participant AuthService
    participant StorageBackend

    Client->>RGWListBuckets: List Buckets Request
    
    RGWListBuckets->>AuthService: Verify Permissions
    alt Permission Denied
        AuthService-->>Client: Access Denied (403)
    else Permission Granted
        RGWListBuckets->>RGWDriver: list_buckets()
        RGWDriver->>StorageBackend: Retrieve Bucket List
        StorageBackend-->>RGWDriver: Bucket List
        RGWDriver-->>RGWListBuckets: Return Bucket Entries
        
        alt Optional Statistics
            RGWListBuckets->>RGWDriver: Retrieve Bucket Statistics
        end
        
        RGWListBuckets-->>Client: Return Bucket List
    end
```