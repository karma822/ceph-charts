```mermaid
flowchart TD
    A[Notification Trigger] --> B{Notification Type}
    
    B -->|Cache Update| C[Prepare Cache Notification]
    B -->|Object Modification| D[Prepare Object Modification Notification]
    B -->|Zone Sync| E[Prepare Zone Synchronization Notification]

    C --> F[Resolve Notification Targets]
    D --> F
    E --> F

    F --> G{Notification Strategy}
    
    G -->|Synchronous| H[Direct Notification]
    G -->|Asynchronous| I[Queue Notification]

    H --> J[Send to Endpoints]
    I --> K[Add to Notification Queue]

    J --> L{Delivery Status}
    K --> L

    L -->|Success| M[Update Notification Status]
    L -->|Failure| N[Error Handling]

    M --> O[Notify Originator]
    N --> O

    style A fill:#f9f,stroke:#333,stroke-width:4px
    style B fill:#bbf,stroke:#f66,stroke-width:2px
    style G fill:#bfb,stroke:#333,stroke-width:2px
    style L fill:#ff9,stroke:#333,stroke-width:2px
```
