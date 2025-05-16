```mermaid
sequenceDiagram
    participant Client
    participant RGWSelectObj_ObjStore_S3
    participant RGWSI_SysObj_Cache
    participant RGWGetObj
    participant S3SelectEngine
    participant StorageBackend

    Client->>RGWSelectObj_ObjStore_S3: Initiate S3 Select Request
    activate RGWSelectObj_ObjStore_S3

    RGWSelectObj_ObjStore_S3->>RGWSI_SysObj_Cache: Check Cached Object
    alt Object Cached
        RGWSI_SysObj_Cache-->>RGWSelectObj_ObjStore_S3: Return Cached Object
        RGWSelectObj_ObjStore_S3-->>Client: Return Cached Results
    else Object Not Cached
        RGWSelectObj_ObjStore_S3->>StorageBackend: range_request(0, 4)
        StorageBackend-->>RGWSelectObj_ObjStore_S3: Return first 4 bytes

        alt Parquet File Validation
            RGWSelectObj_ObjStore_S3->>RGWSelectObj_ObjStore_S3: Validate Parquet Magic Bytes
            alt Invalid File Format
                RGWSelectObj_ObjStore_S3-->>Client: Return Invalid Request Error
            end
        end

        RGWSelectObj_ObjStore_S3->>S3SelectEngine: parse_query(SQL Query)
        RGWSelectObj_ObjStore_S3->>RGWGetObj: execute()
        activate RGWGetObj

        RGWGetObj->>StorageBackend: Retrieve Object Data
        StorageBackend-->>RGWGetObj: Return Object Data

        RGWGetObj->>S3SelectEngine: run_s3select_on_parquet(SQL Query)
        S3SelectEngine-->>RGWSelectObj_ObjStore_S3: Query Results

        RGWSelectObj_ObjStore_S3->>RGWSI_SysObj_Cache: Store Object in Cache
        
        alt Query Successful
            RGWSelectObj_ObjStore_S3-->>Client: Return Filtered Data
        else Query Failed
            RGWSelectObj_ObjStore_S3-->>Client: Return Invalid Request Error
        end

        deactivate RGWGetObj
    end

    deactivate RGWSelectObj_ObjStore_S3
```
