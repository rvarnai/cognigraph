# Cognigraph Domain Context

**Version:** 0.1
**Status:** Proposed
**Project:** Cognigraph

## 1. Purpose

This document defines the domain boundaries of Cognigraph.

It identifies the responsibilities belonging to the Cognigraph domain, its external actors and systems, and the interactions between them.

The purpose is to establish a shared understanding of what Cognigraph manages and what remains outside its domain before defining detailed module responsibilities and application interfaces.

This document is conceptual. It does not prescribe database structures, Java packages, REST endpoints or infrastructure implementation.

## 2. Scope

Cognigraph is an Enterprise Architecture Intelligence Platform that maintains an organization's architecture information and supports its exploration, analysis and governance.

Its domain covers:

- Architecture landscape management.
- Architecture component management.
- Architecture relationship management.
- Business and technology architecture information.
- Ownership and governance information.
- Architecture lifecycle management.
- Architecture change history and provenance.
- Dependency exploration and impact analysis.
- Architecture recommendations and human review.
- Architecture-grounded AI assistance.
- User identity context and role-based authorization.

Cognigraph maintains architecture information as its authoritative source for the managed landscape.

External systems may provide information, but they do not independently determine the authoritative state of the Cognigraph landscape.

## 3. System Boundary

Cognigraph operates within a single organizational architecture landscape per deployment.

The system boundary separates Cognigraph's responsibilities from external actors, data sources and services.

```mermaid
flowchart TB
    subgraph External["External Actors and Systems"]
        Users["Architecture and Governance Users"]
        Admin["Platform Administrator"]
        Files["CSV / JSON Data Sources"]
        AI["Optional AI Provider"]
        Identity["Authentication Infrastructure"]
    end

    subgraph Cognigraph["Cognigraph Domain"]
        Landscape["Architecture Landscape"]
        Components["Architecture Components"]
        Relationships["Architecture Relationships"]
        Governance["Governance and Lifecycle"]
        History["History and Provenance"]
        Analysis["Dependency and Impact Analysis"]
        Recommendations["Architecture Recommendations"]
        Access["User Roles and Authorization"]
    end

    Users --> Landscape
    Users --> Analysis
    Users --> Recommendations
    Admin --> Access

    Files --> Landscape
    Identity --> Access

    Landscape --> Components
    Landscape --> Relationships
    Landscape --> Governance
    Landscape --> History

    Components --> Analysis
    Relationships --> Analysis
    Governance --> Recommendations
    Analysis --> Recommendations

    Analysis -. "Architecture-grounded context" .-> AI
    AI -. "Advisory explanations" .-> Recommendations
```
The diagram represents conceptual responsibilities and interactions, not implementation dependencies.

## 4. Core Domain Responsibilities

### 4.1 Architecture Landscape Management

Cognigraph manages one organizational architecture landscape per deployment.

Its responsibilities include:

- Maintaining architecture components.
- Maintaining architecture relationships.
- Validating architecture information.
- Maintaining component classifications.
- Supporting architecture search and exploration.

The landscape provides the scope within which architecture facts and relationships are managed.

### 4.2 Architecture Relationship Management

Cognigraph maintains explicit relationships between architecture components.

Responsibilities include:

- Relationship type validation.
- Source and target component validation.
- Relationship direction.
- Relationship metadata.
- Relationship consistency.
- Dependency-relevant relationship classification.

Relationship semantics are essential for dependency traversal and impact analysis.

Not every architecture relationship represents a dependency.

### 4.3 Business and Technology Architecture

Cognigraph maintains business and technology information associated with the architecture landscape.

Responsibilities include:

- Business capability management.
- Business application information.
- Technology associations.
- Application lifecycle information.
- Technology lifecycle and support information.
- Ownership information.
- Governance context.

These concepts provide organizational and operational context for architecture analysis.

### 4.4 Architecture History and Provenance

Cognigraph records architecture modifications and their origins.

Responsibilities include:

- Recording architecture changes.
- Maintaining sequential architecture versions.
- Recording responsible users where available.
- Maintaining provenance information.
- Associating analyses with architecture versions.
- Retaining analysis metadata and results.

Architecture history provides change traceability.

It does not imply complete historical state reconstruction or rollback.

### 4.5 Dependency and Impact Analysis

Cognigraph provides deterministic architecture analysis based on modeled components and relationships.

Responsibilities include:

- Direct dependency exploration.
- Transitive dependency traversal.
- Operational impact analysis.
- Change impact analysis.
- Relationship path explanation.
- Identification of potentially affected components.
- Retention of analysis execution context and results.

Analysis results describe potential impacts based on available architecture information.

They do not guarantee actual business consequences.

### 4.6 Architecture Recommendations

Cognigraph provides advisory architecture recommendations based on architecture facts, deterministic analysis and optional AI assistance.

Responsibilities include:

- Identifying potential architecture improvements.
- Providing supporting evidence.
- Recording recommendations.
- Supporting human review decisions.
- Maintaining recommendation status.

Recommendations remain advisory.

Accepting a recommendation does not automatically modify architecture information.

### 4.7 Identity and Authorization

Cognigraph enforces access according to the four predefined roles:

- Administrator.
- Enterprise Architect.
- Architect.
- Viewer.

Responsibilities include:

- Resolving the current user identity.
- Determining the assigned role.
- Enforcing permitted operations.
- Recording relevant security-sensitive activities.

Authorization is enforced by Cognigraph and is not delegated to frontend presentation controls.

## 5. External Actors

### 5.1 Enterprise Architect

Responsible for maintaining and evaluating the enterprise architecture landscape.

Typical interactions:

- Explore architecture information.
- Maintain architecture components and relationships.
- Perform dependency and impact analysis.
- Review architecture recommendations.

### 5.2 Solution Architect

Uses architecture information to understand solution dependencies and evaluate architectural changes.

Typical interactions:

- Explore application dependencies.
- Investigate affected components.
- Review technology and lifecycle information.
- Evaluate architecture recommendations.

### 5.3 Application Owner

Responsible for application-related architecture information.

Typical interactions:

- Review application information.
- Maintain application ownership and lifecycle information where authorized.
- Explore dependencies.
- Assess potential impact.

### 5.4 Technology Governance

Uses architecture information to assess technology lifecycle and governance risks.

Typical interactions:

- Review technology associations.
- Assess unsupported or end-of-life technologies.
- Examine ownership and governance information.
- Review architecture recommendations.

### 5.5 Business Stakeholder

Uses architecture information to understand business capability relationships and potential business impacts.

Typical interactions:

- Explore business capabilities.
- Understand application support relationships.
- Review business impact context.

### 5.6 Platform Administrator

Responsible for the operational administration of Cognigraph.

Typical interactions:

- Manage user access.
- Maintain platform configuration.
- Support deployment and operational activities.

The exact permissions for each actor are governed by the approved authorization requirements and ADR-006.

Actors describe business responsibilities. They do not necessarily correspond one-to-one with authorization roles.

## 6. External Systems and Integrations

### 6.1 Authentication Infrastructure

Cognigraph may integrate with external authentication infrastructure to establish user identity.

The external authentication mechanism is responsible for authenticating the user.

Cognigraph remains responsible for:

- Resolving the authenticated identity.
- Assigning or resolving the Cognigraph role.
- Enforcing authorization.
- Applying access rules to domain operations.

The authentication provider does not determine architecture permissions.

### 6.2 Architecture Data Sources

External architecture information may enter Cognigraph through controlled imports.

Initial supported formats:

- CSV.
- JSON.

Cognigraph is responsible for:

- Parsing incoming information.
- Mapping external records.
- Validating imported information.
- Detecting duplicates according to defined matching rules.
- Presenting import previews.
- Committing valid changes.
- Recording import provenance and resulting changes.

Imported information becomes part of the Cognigraph architecture landscape only after successful validation and commitment.

External source systems do not automatically become authoritative over existing Cognigraph records.

### 6.3 Optional AI Provider

Cognigraph may integrate with an external OpenAI-compatible AI provider.

The AI provider supports natural-language interpretation and architecture-grounded explanations.

Cognigraph remains responsible for:

- Retrieving relevant architecture information.
- Performing deterministic dependency and impact analysis.
- Providing authorized architecture context.
- Controlling information transmitted externally.
- Validating and presenting AI-generated responses.

The AI provider:

- Does not own architecture information.
- Does not independently execute authoritative architecture traversal.
- Does not modify architecture components or relationships.
- Does not determine authorization.
- Does not approve architecture recommendations.

AI availability is optional and must not prevent core architecture functionality.

### 6.4 Future Enterprise Integrations

Potential future integrations include:

- Configuration Management Databases.
- Enterprise Architecture Management platforms.
- IT service management systems.
- External technology catalogues.
- Additional architecture data sources.

These integrations are outside the initial implementation scope.

They may be introduced through controlled integration boundaries when approved requirements justify them.

## 7. Context Interactions

The following table summarizes the primary domain interactions.

| External party | Interaction | Cognigraph responsibility |
|---|---|---|
| Enterprise Architect | Architecture management | Validate and maintain architecture information |
| Solution Architect | Dependency exploration | Provide deterministic relationship traversal |
| Application Owner | Application information | Maintain authorized application data |
| Technology Governance | Technology assessment | Provide lifecycle and governance context |
| Business Stakeholder | Business impact exploration | Present capability and application relationships |
| Platform Administrator | Platform administration | Enforce administrative permissions |
| Authentication Infrastructure | User authentication | Resolve identity and authorize operations |
| CSV/JSON sources | Architecture imports | Validate, preview and commit imported information |
| AI Provider | AI-assisted interpretation | Supply controlled architecture context and validate advisory output |

## 8. Domain Ownership Boundaries

The following responsibilities belong to the Cognigraph domain:

- Architecture component identity and information.
- Architecture relationship semantics.
- Business capability relationships.
- Ownership and lifecycle information.
- Architecture versioning.
- Architecture change history.
- Architecture provenance.
- Dependency and impact analysis.
- Analysis execution records and results.
- Architecture recommendations and review decisions.
- Cognigraph authorization responsibilities.

The following responsibilities remain outside the Cognigraph domain:

- Enterprise identity-provider internals.
- External source-system data ownership.
- External technology catalogue maintenance.
- AI model training and internal provider operations.
- Enterprise-wide business process execution.
- Actual implementation of recommended architecture changes.
- Infrastructure provisioning and host administration.

Cognigraph may integrate with these external responsibilities without taking ownership of them.

## 9. Explicitly Excluded Capabilities

The initial domain scope does not include:

- Multiple organizational landscapes per deployment.
- Multi-tenant architecture management.
- Custom authorization roles.
- Complete historical architecture reconstruction.
- Historical rollback.
- Mandatory bitemporal persistence.
- Automated implementation of architecture recommendations.
- AI-controlled architecture modifications.
- Mandatory external AI availability.
- Full enterprise-wide compliance automation.
- Mandatory CMDB integration.
- Mandatory event-driven integration.
- Infrastructure orchestration through Kubernetes.

These capabilities may be considered through future approved requirements and architecture decisions.

## 10. Relationship to the Conceptual Domain Model

The Conceptual Domain Model describes the domain concepts and their associations.

This document complements it by defining the boundaries within which those concepts operate.

The principal relationship is:

| Domain context responsibility | Related conceptual concepts |
|---|---|
| Architecture landscape management | Architecture Landscape, Architecture Component, Architecture Relationship |
| Business and technology architecture | Business Capability, Business Application, Technology, Ownership, Lifecycle |
| Architecture history | Architecture Version, Architecture Change, Change History, Provenance |
| Dependency and impact analysis | Impact Analysis, Analysis Execution, Analysis Result |
| Recommendations | Recommendation, Supporting Evidence, Review Decision |
| Access | User, Role |

The conceptual model remains independent of implementation-specific module boundaries.

## 11. Relationship to Aggregate Design

Aggregate Design defines consistency boundaries and the domain rules governing changes to domain information.

Domain Context establishes the broader responsibilities within which those aggregates operate.

The two documents serve different purposes:

- Domain Context defines what belongs to the Cognigraph domain.
- Aggregate Design defines which domain concepts must be managed together to preserve consistency.

Neither document independently establishes Java package structures or deployment boundaries.

## 12. Governing Documents

This document is subordinate to:

- Approved Product Vision and Problem Statement.
- Approved Functional Requirements.
- Approved Non-Functional Requirements.
- Approved Use Cases.
- Architecture Principles.
- ADR-001 through ADR-007.
- Cognigraph Domain Glossary.
- Cognigraph Conceptual Domain Model.
- Cognigraph Aggregate Design.

No new functional requirements or accepted architecture decisions are introduced by this document.

## 13. Open Questions

The following matters remain subject to further clarification:

| Question | Status |
|---|---|
| Which external authentication mechanisms will be supported initially? | Open |
| What identity attributes must be retained by Cognigraph? | Open |
| Which external architecture sources will be supported beyond CSV and JSON? | Deferred |
| What import conflict-resolution rules will apply? | Open |
| What AI data-transmission policies must be configurable? | Open |
| Will external technology catalogues be integrated in a future phase? | Deferred |
| What additional governance capabilities may be introduced? | Open |

These questions do not prevent establishing the initial domain boundaries.

## 14. Conclusion

Cognigraph owns the management and interpretation of its architecture landscape.

External actors provide information, perform authorized operations and consume architecture insights.

External systems may provide authentication, architecture data or AI assistance, but Cognigraph retains responsibility for architecture integrity, deterministic analysis, authorization and recommendation governance.

This separation establishes a clear conceptual foundation for subsequent domain and application design.