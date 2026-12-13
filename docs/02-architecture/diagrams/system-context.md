# System Context

```mermaid
flowchart LR
    EA["Enterprise Architect"]
    SA["Solution Architect"]
    AO["Application Owner"]
    VG["Technology Governance"]
    BA["Business Stakeholder"]
    PA["Platform Administrator"]

    subgraph Cognigraph["Cognigraph - confirmed target system"]
        UI["React / TypeScript Frontend"]
        API["Spring Boot Modular Monolith"]
        DB["PostgreSQL"]
    end

    LLM["OpenAI-compatible AI Provider<br/>Optional external system"]
    Files["CSV / JSON Architecture Data"]

    EA --> UI
    SA --> UI
    AO --> UI
    VG --> UI
    BA --> UI
    PA --> UI

    UI --> API
    API --> DB
    API -. optional .-> LLM
    Files --> API
```