```mermaid
sequenceDiagram
    participant main as main()
    participant rgw_global_init as rgw_global_init()
    participant app as rgw::AppMain
    participant timer as SafeTimer
    participant sig as Signal Handlers
    participant storage as Storage
    participant fe as Frontends

    main->>rgw_global_init: Initialize Ceph context
    main->>app: Initialize AppMain
    
    par Frontend Initialization - Part 1
        main->>app: init_frontends1(false)
    and Numa Initialization
        main->>app: init_numa()
    end
    
    alt Daemon Mode
        main->>global_init_daemonize: Daemonize process
    end
    
    main->>timer: Initialize and start init_timer
    main->>+sig: Initialize signal handlers
    sig-->>-main: Signal handlers registered
    
    main->>app: init_perfcounters()
    main->>app: init_http_clients()
    
    main->>storage: Initialize storage
    alt Storage Init Success
        storage-->>main: Success
    else Storage Init Failed
        storage--xmain: Error
        main->>timer: Cancel and shutdown
        main-->>Error: Exit with error
    end
    
    main->>app: cond_init_apis()
    main->>timer: Cancel and shutdown timer
    
    par Additional Initializations
        main->>app: init_ldap()
        main->>app: init_opslog()
        main->>app: init_tracepoints()
        main->>app: init_lua()
    end
    
    main->>fe: Initialize frontends (Phase 2)
    
    loop Main Event Loop
        main->>sig: Wait for shutdown signal
    end
    
    main->>sig: Unregister signal handlers
    main->>app: shutdown()
    main->>sig: Finalize signal handling
    
    Note over main: Cleanup and exit
```