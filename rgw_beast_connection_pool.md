```mermaid
flowchart TD
    A[Connection Pool] -->|Get Connection| B[Check Idle Connections]
    B --> C{Available?}
    C -->|Yes| D[Get from Pool]
    C -->|No| E[Create New Connection]
    D --> F[Validate Connection]
    F --> G{Valid?}
    G -->|Yes| H[Return Connection]
    G -->|No| I[Close & Remove]
    I --> E
    
    subgraph Connection_Lifecycle["Connection Lifecycle"]
        J[New Connection] --> K[Initialize]
        K --> L[Add to Active Pool]
        L --> M[Process Requests]
        M --> N{Idle Timeout?}
        N -->|Yes| O[Move to Idle Pool]
        N -->|No| M
        O --> P{Max Idle Reached?}
        P -->|Yes| Q[Close Oldest]
        P -->|No| R[Keep in Pool]
    end
    
    subgraph Pool_Management["Pool Management"]
        S[Connection Pool Stats]
        T[Max Connections]
        U[Max Idle Connections]
        V[Idle Timeout]
    end
    
    style Connection_Lifecycle fill:#9f9,stroke:#333,stroke-width:2px
    style Pool_Management fill:#99f,stroke:#333,stroke-width:2px
```

## Connection Pool Control Flow

1. **Connection Acquisition**
   - Check for available idle connections
   - Create new connection if none available
   - Validate connection before reuse

2. **Connection Lifecycle**
   - New connections are added to active pool
   - Active connections process requests
   - Idle connections are moved to idle pool
   - Oldest connections are closed when limits are reached

3. **Pool Configuration**
   - `rgw_max_connections`: Maximum total connections
   - `rgw_max_conns_per_route`: Connections per endpoint
   - `rgw_connection_idle_timeout`: Idle timeout
   - `rgw_connection_pool_size`: Maximum pool size

4. **Cleanup**
   - Close connections on errors
   - Clean up idle connections periodically
   - Handle connection timeouts
   - Release resources on shutdown
