# Module Architecture

```mermaid
flowchart TB
    API["REST API / Application Entry Points"]

    subgraph Modules["Cognigraph Modular Monolith"]

        subgraph Core["Architecture Domain"]
            LM["Architecture Landscape<br/><br/>Owns:<br/>Architecture Component"]
            RM["Relationships<br/><br/>Owns:<br/>Architecture Relationship"]
            GV["Governance & Lifecycle<br/><br/>Owns:<br/>Ownership<br/>Technology Association"]
        end

        subgraph Analysis["Analysis and Advisory"]
            DA["Dependency & Impact Analysis<br/><br/>Owns:<br/>Analysis Execution"]
            REC["Recommendations<br/><br/>Owns:<br/>Recommendation"]
            AI["AI Architecture Assistant<br/><br/>No aggregate ownership"]
        end

        subgraph Supporting["Supporting Modules"]
            IA["Identity & Access<br/><br/>Owns:<br/>User"]
            CH["Change History & Provenance<br/><br/>Owns:<br/>Architecture Version<br/>Architecture Change"]
            IMP["Import & Integration<br/><br/>No aggregate ownership"]
            VS["Visualization & Search<br/><br/>No aggregate ownership"]
        end
    end

    PG[("PostgreSQL")]
    LLM["Optional AI Provider"]

    API --> IA
    API --> LM
    API --> RM
    API --> GV
    API --> DA
    API --> REC
    API --> AI
    API --> IMP
    API --> VS
    API --> CH

    IMP --> LM
    IMP --> RM
    IMP --> GV

    DA --> LM
    DA --> RM

    REC --> DA
    REC --> GV

    LM -. "Change recording and version coordination" .-> CH
    RM -. "Change recording and version coordination" .-> CH
    GV -. "Change recording and version coordination" .-> CH

    AI --> LM
    AI --> RM
    AI --> DA
    AI -. Optional .-> LLM

    LM --> PG
    RM --> PG
    GV --> PG
    DA --> PG
    REC --> PG
    IA --> PG
    CH --> PG
```
The dashed relationships represent application-level coordination
with the Change History and Provenance module.

Architecture modifications, corresponding change records and
architecture version advancement must participate in the same
database transaction.

These relationships do not represent direct repository access
or shared aggregate ownership. Each module retains exclusive
control over modification of its own aggregates.