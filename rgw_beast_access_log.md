```mermaid
flowchart TD
    A[Request Received] --> B[Create Log Entry]
    B --> C[Format Log Data]
    C --> D{Log Level Enabled?}
    D -->|Yes| E[Write to Access Log]
    D -->|No| F[Skip Logging]
    
    subgraph Log_Formatting["Log Formatting"]
        G[Client IP]
        H[Request Time]
        I[HTTP Method]
        J[URI]
        K[Status Code]
        L[Response Size]
        M[User Agent]
        N[Request Duration]
    end
    
    subgraph Log_Management["Log Management"]
        O[Log Rotation]
        P[Log Retention]
        Q[Log Compression]
        R[Log Location]
    end
    
    E --> S{Buffer Full or Flush Timeout?}
    S -->|Yes| T[Flush to Disk]
    S -->|No| U[Add to Buffer]
    
    style Log_Formatting fill:#f9f,stroke:#333,stroke-width:2px
    style Log_Management fill:#bbf,stroke:#333,stroke-width:2px
```

## Access Log Control Flow

1. **Log Entry Creation**
   - Triggered for each HTTP request
   - Collects request metadata
   - Checks if logging is enabled for the request

2. **Log Formatting**
   - Combines various request/response fields
   - Supports different log formats (CLF, JSON, etc.)
   - Handles sensitive data masking

3. **Log Writing**
   - Buffers log entries for performance
   - Flushes based on size or time thresholds
   - Handles log rotation and compression

4. **Configuration Options**
   - `rgw_enable_ops_log`: Enable/disable access logging
   - `rgw_log_http_headers`: Log HTTP headers
   - `rgw_log_object_name_utc`: Use UTC for log filenames
   - `rgw_log_native`: Use native format logging
   - `rgw_ops_log_rados`: Store logs in RADOS

5. **Performance Considerations**
   - Asynchronous logging to minimize impact
   - Configurable buffer sizes
   - Batch writes to reduce I/O operations
   - Rate limiting for high-volume logging
