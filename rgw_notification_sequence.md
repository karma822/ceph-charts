```mermaid
sequenceDiagram
    participant Notifier
    participant RGWSI_Notify
    participant NotificationTarget
    participant ZoneGroup
    participant Endpoints

    Notifier->>RGWSI_Notify: Trigger Notification
    activate RGWSI_Notify

    RGWSI_Notify->>ZoneGroup: Resolve Notification Targets
    ZoneGroup-->>RGWSI_Notify: Return Notification Endpoints

    RGWSI_Notify->>Endpoints: Distribute Notification
    activate Endpoints

    alt Synchronous Notification
        Endpoints->>NotificationTarget: Send Notification
        NotificationTarget-->>Endpoints: Acknowledge Receipt
    else Asynchronous Notification
        Endpoints->>NotificationTarget: Queue Notification
        Endpoints-->>RGWSI_Notify: Queued Successfully
    end

    RGWSI_Notify->>Notifier: Notification Status
    deactivate Endpoints
    deactivate RGWSI_Notify
```
