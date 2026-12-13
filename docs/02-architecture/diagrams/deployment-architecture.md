# Deployment Architecture

```mermaid
flowchart TB
    subgraph Host["Self-hosted Environment"]
        subgraph Compose["Docker Compose"]
            FE["Frontend Container<br/>React / TypeScript"]
            BE["Backend Container<br/>Java 25 / Spring Boot"]
            DB["PostgreSQL Container"]
        end

        VOL[("Persistent Database Volume")]
        BACKUP[("Database Backup Storage<br/>Managed by Deployment Owner")]
        CONFIG["Deployment Configuration<br/>Docker Compose and Application Config"]
    end

    USER["User Browser"]
    AI["Optional External AI Provider"]

    USER --> FE
    FE --> BE
    BE --> DB
    DB --- VOL
    DB -. "Backup and restoration" .-> BACKUP
    CONFIG -. "Preserved for recovery" .-> BACKUP
    BE -. "Optional API" .-> AI
```