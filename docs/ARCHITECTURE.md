# Architecture

This document presents the system's architecture in depth.

## System Overview

```mermaid
flowchart LR
    User((User)) -->|Invokes /command in chat| External[Discord Platform]
    External -->|1. POST /interactions signed| System[Embellish]
    System -->|2. ACK deferred response| External
    System -->|3. PATCH @original with rendered output| External
    External -->|Displays rendered message| User
    
    classDef person fill:#08427b,stroke:#052e56,color:#fff,font-size:18px
    classDef system fill:#1168bd,stroke:#0b4884,color:#fff
    classDef external fill:#999999,stroke:#666,color:#fff
    
    class User person
    class System system
    class External external
```

Note: Step **2** must complete within 3 seconds. Step **3** can occur up to 15 minutes later.
