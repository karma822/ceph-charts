```mermaid
classDiagram
    class RGWFrontend {
        <<interface>>
        +init() int
        +run() int
        +stop() void
        +join() void
        +pause_for_new_config() void
        +unpause_with_new_config() void
    }

    class RGWAsioFrontend {
        -std::unique_ptr~Impl~ impl
        +RGWAsioFrontend(env, conf, sched_ctx, io_context)
        +~RGWAsioFrontend()
        +init() int
        +run() int
        +stop() void
        +join() void
        +pause_for_new_config() void
        +unpause_with_new_config() void
    }

    class AsioFrontend {
        -RGWProcessEnv& env
        -RGWFrontendConfig* conf
        -boost::asio::io_context& context
        -std::string uri_prefix
        -ceph::timespan request_timeout
        -size_t header_limit
        -SharedMutex pause_mutex
        -std::unique_ptr~rgw::dmclock::Scheduler~ scheduler
        -std::list~Listener~ listeners
        -ConnectionList connections
        -std::atomic~bool~ going_down
        -RGWAsioBackoff backoff
        +init() int
        +run() int
        +stop() void
        +join() void
        +pause() void
        +unpause() void
        -accept(Listener&, yield_context) void
        -on_accept(Listener&, tcp::socket) void
    }

    class Listener {
        +tcp::endpoint endpoint
        +tcp::acceptor acceptor
        +tcp::socket socket
        +boost::asio::cancellation_signal signal
        +bool use_ssl
        +bool use_nodelay
        +Listener(io_context&)
    }

    class Connection {
        +tcp::socket socket
        +parse_buffer buffer
        +Connection(tcp::socket&&)
        +close(ec) void
        +get_socket() tcp::socket&
    }

    class StreamIO {
        -CephContext* cct
        -Stream& stream
        -timeout_timer& timeout
        -optional_yield y
        -parse_buffer& buffer
        -boost::system::error_code fatal_ec
        +get_fatal_error_code() error_code
        +write_data(buf, len) size_t
        +recv_body(buf, max) size_t
    }

    class RGWProcessEnv {
        +RGWSI_Zone* zone
        +RGWServices* svc
        +rgw::sal::Driver* driver
        +RGWProcess* process
        +RGWProcessFrontend* fe
        +RGWRestfulIO* rest
        +RGWHandler* handler
    }

    RGWAsioFrontend --|> RGWFrontend : implements
    RGWAsioFrontend *-- AsioFrontend : contains
    AsioFrontend o-- Listener : has many
    AsioFrontend o-- Connection : manages
    AsioFrontend --> RGWProcessEnv : uses
    AsioFrontend --> StreamIO : creates
    Listener --> tcp::socket : contains
    Listener --> tcp::acceptor : contains
    Connection --> tcp::socket : contains
    StreamIO --> timeout_timer : uses
```

## Key Components

1. **RGWAsioFrontend**
   - Implements the RGWFrontend interface
   - Manages the AsioFrontend implementation
   - Provides the main interface for the RGW service

2. **AsioFrontend**
   - Core HTTP server implementation
   - Manages listeners and connections
   - Handles request routing and processing

3. **Listener**
   - Manages a single listening endpoint
   - Handles incoming connections
   - Supports both HTTP and HTTPS

4. **Connection**
   - Represents a client connection
   - Manages the socket and I/O buffers
   - Handles request/response cycles

5. **StreamIO**
   - Provides I/O operations with timeout support
   - Handles request/response streaming
   - Manages buffer allocation and deallocation

6. **RGWProcessEnv**
   - Provides access to RGW services and configuration
   - Used by the frontend to process requests
   - Contains references to zone, services, and driver
