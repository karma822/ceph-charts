# RGW Detailed Architecture

## 1. Request Handling Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Beast Frontend
    participant H as RGW Handler
    participant A as RGW Auth
    participant O as RGW Op
    participant R as RADOS
    
    C->>+B: HTTP Request (S3/Swift)
    B->>+H: process_request()
    H->>+A: authorize()
    A-->>-H: Auth Result
    
    alt Auth Failed
        H-->>C: 401 Unauthorized
    else Auth Success
        H->>+O: create_op()
        O-->>-H: RGWOp*
        H->>+O: init_processing()
        O->>R: metadata operations
        O->>R: data operations
        R-->>O: Result
        O-->>-H: Response
        H-->>-B: HTTP Response
        B-->>-C: HTTP Response
    end
```

### Detailed Request Flow
1. **Request Reception**
   - Beast frontend receives HTTP request
   - Request is parsed and wrapped in `req_state`
   - Route is determined based on URL and method

2. **Handler Selection**
   - `RGWREST` selects appropriate handler based on route
   - Common handlers: `RGWHandler_REST_Bucket`, `RGWHandler_REST_Obj`

3. **Authentication**
   - Validates credentials (S3/Swift auth)
   - Verifies permissions using IAM/ACL policies
   - Establishes user context

4. **Operation Execution**
   - Handler creates specific `RGWOp` subclass
   - Operation processes request (read/write/list/delete)
   - Interacts with RADOS via `librados`

## 2. Data Storage and Retrieval

### Data Organization
- **Buckets**: Top-level containers
  - Stored as RADOS objects in `.rgw.buckets` pool
  - Contains bucket metadata and index objects

- **Objects**:
  - Stored as RADOS objects with metadata
  - Data is striped across multiple RADOS objects if large
  - Metadata includes: size, ETag, ACLs, user metadata

### Storage Backend
- **Default**: Uses RADOS Gateway Object Store (RGW)
- **Alternative**: Can use different backends (e.g., NFS)
- **Data Layout**:
  ```
  .rgw.root/
  ├── .rgw.control
  ├── .meta
  │   ├── users.uid
  │   └── users.keys
  └── .rgw.buckets/
      └── [bucket_name]/
          ├── [object_name]_[version_id]
          └── .bucket.meta
  ```

### Read/Write Operations
1. **Write Path**:
   - Data is written to a temporary object
   - Metadata is updated atomically
   - On success, temp object is linked to final location

2. **Read Path**:
   - Resolve object name to RADOS objects
   - Fetch data in parallel from OSDs
   - Reconstruct and return to client

## 3. Authentication and Authorization

### Authentication Methods
1. **S3 Auth v2/v4**
   - Signature-based authentication
   - Supports temporary credentials via STS

2. **Keystone**
   - OpenStack Identity integration
   - Supports token-based auth

3. **LDAP/AD**
   - External user directory integration
   - Role mapping to S3 policies

### Authorization Framework
- **Policies**: JSON-based IAM policies
- **ACLs**: Legacy access control
- **Bucket Policies**: Resource-based policies
- **User Policies**: Identity-based policies

## 4. Performance Considerations

### Caching Layers
1. **RGW Cache**
   - Object metadata caching
   - Bucket index sharding
   - Cache tier configuration

2. **RADOS Cache**
   - BlueStore cache (WAL, DB, KV)
   - OSD memory cache

### Tuning Parameters
```ini
# rgw_frontends configuration
[client.rgw.node1]
rgw_thread_pool_size = 512
rgw_num_rados_handles = 4
rgw_max_chunk_size = 4M

# Cache settings
rgw_cache_enabled = true
rgw_cache_lru_size = 10000
```

### Performance Patterns
- **Small Objects**:
  - Use `rgw_obj_stripe_size` to optimize
  - Consider compression

- **Large Objects**:
  - Enable multipart upload
  - Tune `rgw_multipart_min_part_size`

- **High Throughput**:
  - Increase RGW instances
  - Shard bucket indexes
  - Use SSD/NVMe for OSD journals

## 5. Advanced Topics

### Multi-site Replication
- Async replication between zones
- Metadata sync
- Bucket sync policies

### Lifecycle Management
- Object expiration
- Transition between storage classes
- Automatic cleanup

### Monitoring and Metrics
- Prometheus endpoints
- Performance counters
- Log analysis
