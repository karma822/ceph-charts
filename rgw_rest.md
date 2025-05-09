```mermaid  
sequenceDiagram
    participant Client
    participant RGWRESTFlusher
    participant RGWGetObj_ObjStore
    participant RGWPutObj_ObjStore
    participant RGWDeleteObj_ObjStore
    participant RGWListBucket_ObjStore
    participant RGWCreateBucket_ObjStore
    participant RGWDeleteBucket_ObjStore

    Client->>RGWRESTFlusher: Initialize request
    
    alt Object Operations
        Client->>RGWGetObj_ObjStore: Get Object
        RGWGetObj_ObjStore-->>Client: Return Object Data

        Client->>RGWPutObj_ObjStore: Put Object
        RGWPutObj_ObjStore-->>Client: Object Created

        Client->>RGWDeleteObj_ObjStore: Delete Object
        RGWDeleteObj_ObjStore-->>Client: Object Deleted
    end

    alt Bucket Operations
        Client->>RGWListBucket_ObjStore: List Bucket Contents
        RGWListBucket_ObjStore-->>Client: Return Bucket Contents

        Client->>RGWCreateBucket_ObjStore: Create Bucket
        RGWCreateBucket_ObjStore-->>Client: Bucket Created

        Client->>RGWDeleteBucket_ObjStore: Delete Bucket
        RGWDeleteBucket_ObjStore-->>Client: Bucket Deleted
    end

    RGWRESTFlusher->>Client: Flush Response
```