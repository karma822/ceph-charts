```mermaid
flowchart TD
    A[Beast: async_accept] --> B[Connection::start]
    B --> C[Connection::do_read]
    C --> D[Connection::on_read]
    D --> E[parse_http_request]
    
    subgraph Request_Parsing["Request Parsing"]
        E --> F[parse_request_line]
        F --> G[parse_http_headers]
        G --> H[parse_content_length]
        H --> I[read_request_body]
    end
    
    I --> J[RGWREST::get_handler]
    
    subgraph Handler_Setup["Handler Setup"]
        J --> K[RGWREST::get_handler_from_map]
        K --> L[create_handler_instance]
        L --> M[handler->init]
    end
    
    M --> N[handler->authorize]
    
    subgraph Operation_Execution["Operation Execution"]
        N --> O[handler->read_permissions]
        O --> P[handler->get_op]
        P --> Q[op->verify_permission]
        Q --> R[op->execute]
    end
    
    subgraph RADOS_Interaction["RADOS Interaction"]
        R --> S[get_bucket_info]
        S --> T[get_obj_head]
        T --> U[read_object_data]
        U --> V[process_request]
    end
    
    V --> W[format_response]
    W --> X[Connection::write_response]
    
    style Request_Parsing fill:#f9f,stroke:#333,stroke-width:2px
    style Handler_Setup fill:#9f9,stroke:#333,stroke-width:2px
    style Operation_Execution fill:#bbf,stroke:#333,stroke-width:2px
    style RADOS_Interaction fill:#f99,stroke:#333,stroke-width:2px
```

## Detailed Function Flow

### 1. Connection Establishment
- `Beast::async_accept`: Accepts new connections
- `Connection::start`: Initializes connection state
- `Connection::do_read`: Starts async read operation

### 2. Request Parsing
- `parse_http_request`: Parses HTTP request line
- `parse_http_headers`: Processes HTTP headers
- `read_request_body`: Reads request body if present

### 3. Handler Selection
- `RGWREST::get_handler`: Finds handler based on URI
- `create_handler_instance`: Instantiates appropriate handler
- `handler->init`: Initializes handler with request context

### 4. Authentication & Authorization
- `handler->authorize`: Validates credentials
- `handler->read_permissions`: Checks permissions
- `get_op`: Creates operation instance

### 5. Operation Execution
- `op->verify_permission`: Verifies operation-level permissions
- `op->execute`: Executes the operation
- `process_request`: Handles request processing logic

### 6. Response Generation
- `format_response`: Formats response based on result
- `Connection::write_response`: Sends response to client

## Key Functions

- **Beast Layer**:
  - `async_accept`, `async_read`, `async_write`
  - `parse_request`, `parse_headers`

- **RGW Handler Layer**:
  - `RGWHandler_REST::init_from_header`
  - `RGWHandler_REST::authorize`
  - `RGWHandler_REST::read_permissions`

- **Operation Layer**:
  - `RGWOp::verify_permission`
  - `RGWOp::execute`
  - `RGWOp::send_response`

- **Storage Layer**:
  - `RGWRados::get_bucket_info`
  - `RGWRados::get_obj_head`
  - `RGWRados::read_object_data`

This flow shows how a request moves from the Beast frontend through the RGW handler system to the actual storage operations and back.
