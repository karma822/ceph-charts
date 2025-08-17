```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Accepting: Start listening
    Accepting --> Connected: New connection
    
    state Connected {
        [*] --> Reading
        Reading --> Processing: Headers received
        Processing --> Writing: Response ready
        Writing --> Reading: Next request
        Writing --> Closing: Connection close
        Closing --> [*]
    }
    Connected --> Closed: Connection closed
    Closed --> [*]
    
    state Processing {
        [*] --> Auth
        Auth --> Authorized: Success
        Auth --> Error: Failed
        Authorized --> ProcessOp
        ProcessOp --> Complete: Success
        ProcessOp --> Error: Failed
        Complete --> [*]
        Error --> [*]
    }
```