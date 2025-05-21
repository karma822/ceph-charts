```mermaid
sequenceDiagram
    participant Client
    participant RGWAsioFrontend
    participant AsioFrontend
    participant Connection
    participant RGWProcessEnv
    participant RGWHandler_REST
    participant RGWOp

    Client->>RGWAsioFrontend: HTTP Request
    activate RGWAsioFrontend
    
    RGWAsioFrontend->>AsioFrontend: Forward to implementation
    activate AsioFrontend
    
    AsioFrontend->>Connection: Accept connection
    activate Connection
    
    loop For each request on connection
        Connection->>AsioFrontend: Read HTTP headers
        AsioFrontend->>RGWProcessEnv: Create RGWProcessRequest
        activate RGWProcessEnv
        
        RGWProcessEnv->>RGWHandler_REST: Create handler
        activate RGWHandler_REST
        
        RGWHandler_REST->>RGWOp: Create operation
        activate RGWOp
        
        RGWOp->>RGWOp: Process request
        RGWOp->>RGWHandler_REST: Return result
        deactivate RGWOp
        
        RGWHandler_REST->>Connection: Write response
        deactivate RGWHandler_REST
        deactivate RGWProcessEnv
    end
    
    Connection-->>Client: HTTP Response
    deactivate Connection
    deactivate AsioFrontend
    deactivate RGWAsioFrontend
```