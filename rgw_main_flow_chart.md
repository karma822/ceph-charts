```mermaid
flowchart TD
    A[Start] --> B[Redirect stderr to stdout]
    B --> C[Set Ceph defaults]
    C --> D[Parse command line arguments]
    D --> E{Show help?}
    E -->|Yes| F[Show usage and exit]
    F --> END[End]
    E -->|No| G[Initialize Ceph context]
    G --> H[Initialize AppMain]
    H --> I[Initialize Frontends Phase 1]
    I --> J[Initialize NUMA]
    J --> K{Daemon mode?}
    K -->|Yes| L[Daemonize process]
    K -->|No| M[Continue]
    L --> M
    M --> N[Initialize initialization timer]
    N --> O[Initialize signal handlers]
    O --> P[Initialize performance counters]
    P --> Q[Initialize HTTP clients]
    Q --> R[Initialize storage]
    R --> S{Storage init success?}
    S -->|No| T[Shutdown timer and exit]
    T --> END
    S -->|Yes| U[Initialize conditional APIs]
    U --> V[Cancel init timer]
    V --> W[Initialize LDAP, OpsLog, Tracepoints, Lua]
    W --> X[Initialize Frontends Phase 2]
    X --> Y{Frontend init success?}
    Y -->|No| Z[Shutdown and exit with error]
    Z --> END
    Y -->|Yes| AA[Wait for shutdown signal]
    AA --> AB[Shutdown signal received]
    AB --> AC[Cleanup signal handlers]
    AC --> AD[Shutdown application]
    AD --> AE[Final cleanup]
    AE --> AF[Exit]
    AF --> END
    
    style A fill:#9f9,stroke:#333,stroke-width:2px
    style F fill:#f9f,stroke:#333,stroke-width:1px
    style T fill:#f99,stroke:#333,stroke-width:1px
    style Z fill:#f99,stroke:#333,stroke-width:1px
    style AF fill:#9f9,stroke:#333,stroke-width:2px
    ```