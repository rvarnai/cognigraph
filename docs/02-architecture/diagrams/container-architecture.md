# Container Architecture

```mermaid
flowchart TB
    subgraph Browser["User Browser"]
        UI["React / TypeScript<br/>Architecture UI"]
    end

    subgraph App["Docker Compose Environment"]
        Backend["Cognigraph Backend<br/>Java 25 / Spring Boot<br/>Modular monolith"]
        PG["PostgreSQL"]
    end

    LLM["Configured AI Provider"]
    Import["CSV / JSON Files"]

    UI -->|"REST / JSON"| Backend
    Backend -->|"Persistence"| PG
    Backend -. "Optional API" .-> LLM
    Import -->|"User-initiated import"| Backend
```