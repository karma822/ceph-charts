```mermaid
flowchart TD
    A[Client Request] --> B[Listener::async_accept]
    B --> C[Connection::start]
    C --> D[Connection::do_read]
    D --> E[Connection::on_read]
    
    subgraph Connection_Handler["Connection Handler"]
        E --> F[parse_request]
        F --> G{Valid Request?}
        G -->|Yes| H[Process Headers]
        G -->|No| I[Send 400 Bad Request]
        H --> J[Create RGWProcessRequest]
        J --> K[Get RGWHandler]
        K --> L[Authorize Request]
        L --> M[Execute Operation]
        M --> N[Format Response]
        N --> O[Send Response]
    end
    
    O --> P{Keep-Alive?}
    P -->|Yes| D
    P -->|No| Q[Close Connection]
    
    subgraph RGW_Processing["RGW Processing"]
        K --> R[RGWREST::get_handler]
        R --> S[Create Specific Handler]
        S --> T[Handler::init]
        T --> U[Handler::authorize]
        U --> V[Handler::execute]
    end
    
    style Connection_Handler fill:#f9f,stroke:#333,stroke-width:2px
    style RGW_Processing fill:#bbf,stroke:#333,stroke-width:2px
```

## Request Handling Flow

1. **Connection Establishment**
   - `Listener` accepts new connections asynchronously
   - Creates a new `Connection` object for each client
   - Starts reading the request data

2. **Request Processing**
   - Parses the HTTP request line and headers
   - Validates the request format
   - Creates appropriate RGW handler based on the request
   - Processes authentication and authorization

3. **Operation Execution**
   - Executes the requested operation (GET/PUT/DELETE, etc.)
   - Interacts with RADOS backend if needed
   - Formats the response

4. **Response & Cleanup**
   - Sends the response back to client
   - Handles connection keep-alive or close
   - Cleans up resources
