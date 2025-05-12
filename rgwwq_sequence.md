```mermaid
sequenceDiagram
    participant Client
    participant WorkQueue as RGWWQ
    participant ThreadPool
    participant RequestHandler
    participant PerfCounter

    Client->>WorkQueue: Enqueue Request
    WorkQueue->>ThreadPool: Request Processing
    ThreadPool->>PerfCounter: Increment Active Requests
    ThreadPool->>RequestHandler: handle_request()
    RequestHandler-->>ThreadPool: Process Complete
    ThreadPool->>PerfCounter: Decrement Active Requests
    ThreadPool->>WorkQueue: Release Request Throttle
```
