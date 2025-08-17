```mermaid
classDiagram
    class RGWOp {
        <<abstract>>
        +execute() : void
        +get_type() : int
        +get_name() : const char*
        #op_ret : int
        #op_name : const char*
    }
    
    class RGWHandler {
        <<interface>>
        +init_permissions() : int
        +authorize() : int
        +read_permissions() : int
        +get_op() : RGWOp*
    }
    
    class RGWHandler_REST {
        +init_from_header() : int
        +postauth_init() : int
        +rgw_rest_init() : int
        +get_req_state() : req_state*
    }
    
    class RGWHandler_REST_ObjStore {
        +get_obj() : int
        +put_obj() : int
        +delete_obj() : int
        +post_obj() : int
    }
    
    class RGWHandler_REST_Bucket {
        +get_bucket() : int
        +put_bucket() : int
        +delete_bucket() : int
    }
    
    class RGWOp_ObjStore_GetObj {
        +execute() : void
        -get_data() : int
    }
    
    class RGWOp_ObjStore_PutObj {
        +execute() : void
        -get_data() : int
    }
    
    class RGWREST {
        <<singleton>>
        +get_handler() : RGWHandler*
        -handlers : map<string, RGWHandler_Op*>
    }
    
    class req_state {
        +op : RGWOp*
        +bucket : RGWBucketInfo
        +object : rgw_obj_key
        +user : RGWUserInfo
        +dialect : string
        +format : int
    }
    
    RGWHandler <|.. RGWHandler_REST: implements
    RGWHandler_REST <|-- RGWHandler_REST_ObjStore: extends
    RGWHandler_REST_ObjStore <|-- RGWHandler_REST_Bucket: extends
    
    RGWOp <|-- RGWOp_ObjStore_GetObj
    RGWOp <|-- RGWOp_ObjStore_PutObj
    
    RGWHandler_REST *-- req_state: uses
    RGWHandler_REST --> RGWOp: creates
    RGWREST --> RGWHandler: creates
```

## RGWOp Class Hierarchy

### Core Classes
- **RGWOp**: Abstract base class for all RGW operations
- **RGWHandler**: Interface for request handlers
- **req_state**: Contains request context and state

### Request Flow
1. **Beast** receives HTTP request
2. **RGWHandler_REST** processes the request
3. **RGWREST** selects appropriate handler
4. Handler creates specific **RGWOp** instance
5. **RGWOp::execute()** processes the request

### Key Relationships
- Handlers are created based on request URI and method
- Each handler creates specific RGWOp instances
- req_state maintains request context across operations
- RGWREST acts as a factory for handlers
