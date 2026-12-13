# Cognigraph Architecture Blueprint

**Version:** 0.1
**Status:** Proposed
**Project:** Cognigraph

This document defines the proposed initial architecture of Cognigraph.
It establishes the architectural structure, technology choices, module
responsibilities, integration boundaries, deployment model and quality
attribute realization.

It does not declare application implementation complete or convert
unresolved recommendations into accepted decisions.

## 1. Introduction

Cognigraph is an Enterprise Architecture Intelligence Platform that
maintains architecture information, dependency relationships and governance
data.

The platform provides:

- Architecture component and relationship management.
- Architecture visualization and exploration.
- Dependency and impact analysis.
- Business and technology governance information.
- Architecture change history and provenance.
- AI-assisted architecture exploration.
- Controlled imports from external architecture sources.
- Architecture recommendations and review workflows.

The authoritative baseline consists of:

- Approved Product Vision and Problem Statement.
- Approved Functional Requirements.
- Approved Non-Functional Requirements.
- Approved Use Cases.
- Architecture Principles.
- ADR-001 through ADR-007.
- Cognigraph Domain Glossary.
- Cognigraph Conceptual Domain Model.
- Cognigraph Aggregate Design.

The requirements traceability document remains proposed and does not
contain complete individual FR-to-UC or NFR applicability mappings.

## 2. Architectural Drivers

| Driver | Origin | Accepted constraints |
|---|---|---|
| Unified architecture model | Product Vision OBJ-01 and OBJ-02; FR-001–FR-009 | Explicit components and relationships |
| Explainable dependency and impact analysis | Problem Statement scenarios 1–4; FR-015–FR-022 | Traceable relationship paths |
| Modular monolith | Architecture Principles AP-001–AP-003; ADR-001 | One backend deployable; explicit modules |
| PostgreSQL system of record | FR-003, FR-007, FR-042–FR-044; ADR-002 and ADR-005 | One relational database initially |
| Optional architecture-grounded AI | Product Vision OBJ-05; FR-033–FR-037; ADR-003 | Backend-controlled; read-only; core functions work without AI |
| Single-tenant self-hosted deployment | FR-001; NFR-035 and NFR-038; ADR-004 | One landscape per deployment |
| Role-based server authorization | FR-038–FR-041; NFR-007–NFR-009; ADR-006 | Four predefined roles; backend enforcement |
| Historical analysis explanation | FR-022 and FR-042; ADR-007 | Sequential version identifiers; analysis metadata and results |
| Import and integration | FR-028–FR-032; UC-013 | CSV and JSON initially; adapter boundary |
| Maintainability and observability | NFR-020–NFR-026 | Architecture tests, CI, structured logging and health endpoints |
| Reproducible deployment | NFR-033–NFR-036; ADR-005 | Docker and Docker Compose |

## 3. Architectural Overview

The proposed initial system consists of three principal application areas:

1. A React and TypeScript frontend responsible for presentation and
   interaction.
2. A Java 25 and Spring Boot backend implemented as one modular monolith.
3. PostgreSQL as the sole initial persistence technology.

The backend is divided into logical application modules connected through
explicit interfaces.

Modules share the backend process and PostgreSQL database. They do not,
however, share unrestricted access to internal implementations or
persistence repositories.

Each domain aggregate has one owning module. Cross-module interactions
take place through explicitly defined public application interfaces.

The external AI provider is optional.

Architecture retrieval and dependency analysis remain under the control
of backend services. The frontend does not communicate directly with
the AI provider.

The initial architecture does not require:

- Microservices.
- Distributed transactions.
- Graph databases.
- Event sourcing.
- Kubernetes.
- Independently deployable domain modules.
- Mandatory external AI availability.

## 4. System Context

See [System Context Diagram](diagrams/system-context.md).

The system context identifies Cognigraph, its external actors and
the external systems with which it interacts.

The principal external actors are:

- Enterprise Architect.
- Solution Architect.
- Application Owner.
- Technology Governance.
- Business Stakeholder.
- Platform Administrator.

The principal external systems are:

- Authentication infrastructure.
- Optional OpenAI-compatible AI provider.
- External architecture data sources using CSV or JSON.

Cognigraph remains responsible for architecture information integrity,
authorization, deterministic analysis and recommendation governance.

External systems may provide authentication, architecture information
or AI assistance without becoming authoritative owners of Cognigraph
architecture information.

## 5. Container Architecture

See [Container Architecture Diagram](diagrams/container-architecture.md).

The initial application consists of:

- React and TypeScript frontend.
- Java 25 and Spring Boot backend.
- PostgreSQL database.

The frontend communicates with the backend through REST and JSON APIs.

The backend communicates with PostgreSQL for persistence and may
communicate with an optional external AI provider.

The frontend does not access PostgreSQL or external AI providers directly.

The backend is deployed as one modular monolith.

Multiple complete backend instances may be introduced for horizontal
capacity, subject to the stateless backend assumptions described in
Section 11.

Independent module deployment and per-module scaling are outside
the initial architecture.

## 6. Module Architecture

The backend is organized as a modular monolith consisting of domain and
application modules with explicit responsibilities and dependency boundaries.

Module boundaries derive from the approved requirements, use cases and
Aggregate Design v0.3.

### 6.1 Module Responsibilities and Aggregate Ownership

| Module | Responsibilities | Owned Aggregates | Principal Requirements |
|---|---|---|---|
| Identity and Access | User identity, role resolution and authorization enforcement | User | FR-038–FR-041, NFR-007–NFR-009, ADR-006 |
| Architecture Landscape | Architecture component and landscape management | Architecture Component | FR-001–FR-005, UC-001–UC-002 |
| Relationships | Relationship management, validation and relationship semantics | Architecture Relationship | FR-006–FR-009, UC-003 |
| Visualization and Search | Search, visualization and UI-oriented architecture projections | None | FR-004, FR-010–FR-014, UC-004, UC-006 |
| Dependency and Impact Analysis | Direct and transitive dependency traversal, impact analysis and result retention | Analysis Execution | FR-015–FR-022, UC-004–UC-005, ADR-007 |
| Governance and Lifecycle | Ownership, technology associations, lifecycle and business capability governance | Ownership, Technology Association | FR-023–FR-027, FR-045, UC-007–UC-009 |
| Import and Integration | CSV/JSON parsing, mapping, validation, import preview and orchestration | None | FR-028–FR-032, UC-013 |
| Change History and Provenance | Architecture version advancement, change records, provenance and audit access | Architecture Version, Architecture Change | FR-042–FR-044, UC-012, ADR-007 |
| Recommendations | Architecture recommendations, supporting evidence and review lifecycle | Recommendation | FR-046–FR-048, UC-011 |
| AI Architecture Assistant | Provider abstraction, architecture-grounded retrieval and AI-assisted exploration | None | FR-033–FR-037, UC-010–UC-011, ADR-003 |

Aggregate ownership is defined in the Aggregate Design document.

A module without aggregate ownership provides an application capability,
orchestration, integration or presentation service. It does not become an
alternative owner of authoritative domain information.

### 6.2 Aggregate Ownership Rules

The following rules apply:

1. Every aggregate has exactly one owning module.
2. Only the owning module may modify its aggregates.
3. Other modules interact through explicitly defined public application interfaces.
4. Cross-module references use stable identifiers.
5. Cross-module repository access is prohibited.
6. Internal domain objects must not be exposed as public module contracts.
7. Shared PostgreSQL access does not imply shared aggregate ownership.
8. Application-level transaction coordination must preserve module ownership boundaries.
9. Public module interfaces define the permitted operations that other
   modules may invoke.
10. Public module interfaces expose application-level operations and
    stable identifiers rather than internal domain objects or
    persistence models.
11. Modules must not depend on another module's internal application
    services, repositories or persistence implementations.
12. Read operations and modification operations must be distinguishable
    in the public module contracts.
13. Modules remain responsible for enforcing their own aggregate
    invariants, regardless of which module initiates an operation.

These rules establish logical boundaries within the modular monolith.
They do not require independently deployable modules.

### 6.3 Module Interaction and Dependencies

Modules communicate through public application interfaces.

The principal interaction relationships are:

- Visualization and Search consumes read-oriented capabilities from Architecture Landscape, Relationships and Governance and Lifecycle.
- Dependency and Impact Analysis retrieves authoritative architecture information from Architecture Landscape and Relationships.
- Governance and Lifecycle references Architecture Components through stable identifiers.
- Import and Integration coordinates architecture modifications through the owning modules.
- Change History and Provenance coordinates architecture version advancement and change recording with architecture-modifying modules.
- Recommendations consumes dependency analysis and governance capabilities.
- AI Architecture Assistant consumes architecture retrieval, relationship, analysis and governance capabilities.
- Identity and Access provides authorization capabilities to protected application operations.

The AI Architecture Assistant does not directly access PostgreSQL or modify architecture aggregates.

Module dependencies must be explicit and directed. Circular module dependencies are prohibited.

#### 6.3.1 Public Module Application Interfaces

Each module exposes a defined set of public application interfaces
for capabilities consumed by other modules.

These interfaces define:

- Supported application operations.
- Required input parameters and returned results.
- Stable identifiers used for cross-module references.
- Authorization requirements.
- Expected validation and business-rule failures.
- Whether an operation reads or modifies authoritative domain data.

Public interfaces must not expose:

- Repository interfaces or implementations.
- Database entities or persistence models.
- Internal aggregate implementation details.
- Internal domain services.

A consuming module must use the public application interface
of the module responsible for the requested capability.

The owning module remains responsible for validating and enforcing
its aggregate invariants.

#### 6.3.2 Cross-Module Application Coordination

Application services may coordinate operations across multiple
modules when a use case requires changes to aggregates owned
by different modules.

The module initiating the operation coordinates the required
application interface calls without directly accessing the
repositories or modifying aggregates of other modules.

Where a use case requires atomic changes across multiple modules,
the application service establishes the transaction boundary.

For the initial implementation, Spring-managed PostgreSQL
transactions provide the consistency boundary for coordinated
operations.

Each participating module remains responsible for its own
aggregate modifications.

The detailed Java interface definitions and application service
implementations belong to implementation design and are not
specified by this architecture blueprint.

### 6.4 Cross-Module Transaction Coordination

Architecture modifications must coordinate the relevant owning modules and Change History and Provenance.

A successful architecture modification must commit consistently with:

- The corresponding aggregate modifications.
- Architecture Change records.
- Architecture Version advancement.

A transaction containing multiple architecture modifications advances the architecture version once.

The initial implementation uses Spring-managed transactions backed by PostgreSQL.

Transaction coordination must not bypass aggregate ownership or expose internal repository implementations across modules.

### 6.5 Module Architecture Diagram

See [Module Architecture Diagram](diagrams/module-architecture.md).

The diagram represents proposed logical module boundaries and interactions,
not implemented components or independently deployable services.

### 6.6 Aggregate Ownership

The domain aggregates and their owning modules are defined in the
[Cognigraph Aggregate Design](../../04-domain/aggregate-design.md) document.

Each aggregate has exactly one owning module. Only that module may modify
its aggregates. Other modules interact through explicitly defined public
application interfaces.

Cross-module operations are coordinated through application services
and Spring-managed PostgreSQL transactions.

Import, Visualization and Search, and AI Architecture Assistant are
supporting modules and do not own independent domain aggregates.

The detailed aggregate boundaries, invariants, cardinalities and
consistency rules are maintained in the Aggregate Design document.

### 6.7 Module Design

The detailed module responsibilities, public application interfaces,
permitted dependencies and transaction coordination rules are
defined in the [Module Design](module-design.md) document.

The Module Design is subordinate to this Blueprint and the
accepted Architecture Decisions.

### 6.8 Cross-Module Interaction and Transaction Coordination

Architecture modifications may involve multiple domain aggregates owned by
different modules.

Cross-module operations are coordinated through application services
and Spring-managed PostgreSQL transactions.

For architecture modifications, the following responsibilities apply:

1. The owning domain module validates and modifies its aggregates.
2. Change History and Provenance records the corresponding architecture
   modification.
3. Architecture Version advances the landscape version.
4. All modifications, change records and version advancement commit
   within the same database transaction.

For example, creating or updating an Architecture Component involves:

- **Architecture Landscape:** validates and modifies the Architecture
  Component aggregate.
- **Change History and Provenance:** creates the corresponding
  Architecture Change record.
- **Architecture Version:** advances the architecture data version.
- **PostgreSQL transaction:** ensures that all changes commit or roll
  back together.

A successful transaction containing multiple architecture modifications
advances the architecture version exactly once.

Read operations do not create architecture change records or advance
architecture versions.

Failed transactions must not leave partially committed architecture
modifications, change records or version advancements.

Modules must coordinate these operations through explicitly defined
application interfaces. Cross-module repository access and direct
modification of aggregates owned by another module are prohibited.

The detailed aggregate consistency rules are defined in the
[Cognigraph Aggregate Design](../../04-domain/aggregate-design.md).

### 6.9 Import Coordination

Architecture data imports are coordinated by the Import and Integration
module through the public application interfaces of the modules that own
the affected aggregates.

The Import and Integration module is responsible for:

1. Parsing supported CSV and JSON files.
2. Mapping external records to internal domain representations.
3. Validating imported attributes and relationship references.
4. Detecting duplicates and conflicting records according to defined
   matching rules.
5. Presenting a preview of proposed changes.
6. Coordinating the application of approved changes.
7. Reporting import results.

The Import and Integration module does not directly modify aggregates
owned by other modules.

Import operations may involve multiple owning modules:

- **Architecture Landscape:** creates or updates Architecture Components.
- **Relationships:** creates or updates Architecture Relationships.
- **Governance and Lifecycle:** creates or updates Ownership and
  Technology Association records.
- **Change History and Provenance:** records committed architecture
  modifications and coordinates architecture version advancement.

The Import and Integration module coordinates the import workflow,
while aggregate ownership and transactional consistency remain with
the respective domain modules and application services.

The detailed import schemas, duplicate matching rules and conflict
resolution behavior remain subject to further design.

The aggregate ownership and transaction consistency rules are defined
in the [Cognigraph Aggregate Design](../../04-domain/aggregate-design.md).

#### 6.9.1 Import Identity Matching

Import identity matching must distinguish existing architecture
elements from new elements without relying on names alone.

The following rules apply:

1. Stable Cognigraph identifiers must be used when available.
2. External identifiers may be used when an explicit and
   documented mapping to Cognigraph identity exists.
3. Component names alone must not establish component identity.
4. Fallback matching rules must be explicitly defined in the
   supported import specification.
5. Multiple matching candidates must be reported as ambiguous
   and must not be resolved automatically.
6. Duplicate records within the same import file must be detected
   and reported.
7. Conflicting existing records must not be silently overwritten.

Import identity matching must be deterministic and consistent
across supported import formats.

#### 6.9.2 Import Transaction Semantics

Architecture imports use all-or-nothing transaction semantics
in the initial implementation.

The import workflow separates validation and preview from
architecture modification.

Before execution:

- The uploaded file must be parsed.
- Imported records must be validated.
- Existing records and potential duplicates must be identified.
- Proposed creations and updates must be presented to the user.
- The user must explicitly confirm the import.

Preview and cancellation are read-only operations and must not
modify authoritative architecture data.

After confirmation, the import application service coordinates
the required architecture modifications through the public
application interfaces of the owning modules.

All accepted modifications, corresponding architecture change
records and architecture version advancement must participate
in one Spring-managed PostgreSQL transaction.

A successful import advances the architecture version exactly
once, regardless of the number of modified aggregates.

If execution fails, the complete transaction must roll back.
No partially committed architecture modifications, change
records or version advancements are permitted.

Imports containing unresolved validation errors must not proceed
to execution.

Conflicting existing records must not be silently overwritten.

## 7. Domain and Data Architecture

The conceptual domain includes:

- Architecture Landscape.
- Architecture Components.
- Architecture Relationships.
- Business Capabilities.
- Ownership and Teams.
- Technologies and Technology Associations.
- Lifecycle information.
- Architecture Versions.
- Architecture Changes and Provenance.
- Impact Analysis Executions and Results.
- Architecture Recommendations and Review Decisions.
- Users and Roles.

PostgreSQL is the initial system of record.

It stores architecture information, relationships, ownership, lifecycle,
governance information, users, roles, change history, provenance and
analysis records.

Database-specific models remain behind repository or data-access
interfaces.

### 7.1 Architecture Information

Architecture Components and Architecture Relationships are independently
managed aggregates.

Relationships reference source and target components through stable
identifiers.

Relationship semantics are explicit and essential for dependency
traversal and impact analysis.

The domain must validate:

- Component identity.
- Component classification.
- Relationship type.
- Relationship source and target.
- Landscape membership.
- Relationship direction.
- Applicable relationship-specific rules.

Not every architecture relationship represents a dependency.

### 7.2 Business and Technology Information

Business capabilities are represented as architecture components.

Ownership and Technology Associations are independently managed
domain concepts.

Lifecycle and governance information provides organizational and
operational context for architecture analysis.

Reusable technology catalogue management is not required initially.

### 7.3 Domain Ownership

The ownership of domain information follows the Aggregate Design.

No module may modify another module's aggregates directly.

Cross-aggregate consistency is coordinated through application services.

## 8. Data Versioning and Reproducibility

ADR-007 is accepted and establishes the initial architecture versioning
approach.

The initial implementation provides:

- A monotonically increasing architecture data version per landscape.
- Transactional version advancement with successful architecture changes.
- Version association with architecture change-history records.
- Impact analysis metadata and result retention.
- Identification of the architecture version used by each analysis.

Architecture versioning provides logical identification of architecture
states.

It does not imply complete historical architecture snapshots or guaranteed
historical state reconstruction.

### 8.1 Version Advancement

The following rules apply:

1. Successful architecture modifications advance the version.
2. Read operations do not advance the version.
3. Failed transactions do not advance the version.
4. Multiple modifications within one business transaction advance the
   version once.
5. Version advancement and corresponding change records commit together.

### 8.2 Analysis Reproducibility

Every retained analysis execution identifies:

- Architecture version.
- Initiating user where applicable.
- Execution timestamp.
- Analysis type.
- Impact subject.
- Material analysis parameters.
- Retained analysis result.

Historical analysis results remain associated with their original
execution and architecture version.

The retained result explains what the original analysis produced.

Exact historical rerun capability is not guaranteed because complete
historical architecture reconstruction is outside the initial scope.

### 8.3 Temporal Semantics

The following temporal concepts must remain distinct:

| Concept | Meaning |
|---|---|
| Architecture Version | Logical identifier of the architecture state |
| Transaction Time | When Cognigraph records and commits a change |
| Valid Time | When an architecture fact is considered valid in the modeled enterprise |
| Analysis Time | When an analysis is executed |

Relationship validity periods, where implemented, represent valid-time
information.

They must not be confused with architecture version numbers or transaction
timestamps.

Mandatory bitemporal persistence is outside the initial architecture.

## 9. Security Architecture

ADR-006 is accepted and defines the initial authorization model.

The four supported roles are:

- Administrator.
- Enterprise Architect.
- Architect.
- Viewer.

Each user has exactly one assigned role.

### 9.1 Authentication and Authorization

The architecture separates authentication from authorization.

Authentication establishes the current user identity.

Authorization resolves the Cognigraph role and determines whether the
requested operation is permitted.

Authentication infrastructure may be external.

Cognigraph remains responsible for:

- Resolving the authenticated identity.
- Resolving the assigned Cognigraph role.
- Enforcing permitted operations.
- Applying authorization to domain operations.

### 9.2 Authentication Implementation

The initial Cognigraph implementation uses application-managed
authentication.

Cognigraph establishes the authenticated user identity and resolves
the user's assigned role within the application.

External identity-provider integration, including enterprise
single sign-on, is deferred and is not an initial deployment
dependency.

The authentication implementation must remain compatible with
future identity-provider integration without changing the
authorization model defined by ADR-006.

### 9.3 Enforcement

Authorization is enforced by backend application services and protected
endpoints.

Frontend controls are presentational and never authoritative.

Modules must not bypass authorization through internal application
interfaces.

Security-sensitive activities must be auditable.

Sensitive data and credentials must not be written to logs unnecessarily.

### 9.4 Initial Scope Exclusions

The initial authorization model does not include:

- Custom authorization roles.
- Multiple roles per user.
- Resource-level permissions.
- Multi-tenant authorization.
- Authorization delegated to external AI providers.

## 10. Integration Architecture

### 10.1 REST API

The frontend and backend communicate through REST and JSON APIs.

The API is documented using OpenAPI.

API versioning, pagination, filtering and error conventions remain
implementation standards to be defined before detailed API design.

### 10.2 Architecture Data Import

CSV and JSON imports use a dedicated adapter and application boundary.

The initial import workflow consists of:

1. Parse incoming information.
2. Map external records to internal domain representations.
3. Validate attributes and relationship references.
4. Detect duplicates according to defined matching rules.
5. Present an import preview.
6. Commit valid changes transactionally.
7. Record change history and provenance.

External format-specific representations must not become domain types.

Import coordinates operations through the public application interfaces
of the owning domain modules.

It does not own authoritative architecture information.

The initial implementation does not require scheduled imports or
mandatory integration middleware.

### 10.3 AI Provider

The AI provider integration is isolated behind an internal interface.

The backend remains responsible for:

- Retrieving relevant architecture information.
- Performing deterministic dependency and impact analysis.
- Applying authorization.
- Controlling information transmitted externally.
- Validating and presenting AI-generated responses.

The AI provider:

- Does not own architecture information.
- Does not independently execute authoritative architecture traversal.
- Does not modify architecture components or relationships.
- Does not determine authorization.
- Does not approve architecture recommendations.

AI availability is optional and must not prevent core architecture
functionality.

#### 10.3.1 Conversation Context

AI conversation context must not depend on mutable state held
exclusively by an individual backend instance.

For the initial implementation, conversation context is supplied
explicitly with follow-up requests.

This approach supports multiple complete backend instances
without requiring server-local conversation state.

Persistent conversation history is not an initial infrastructure
requirement and may be considered separately if approved
requirements establish a need for it.

### 10.4 Future Integrations

Potential future integrations include:

- Configuration Management Databases.
- Enterprise Architecture Management platforms.
- IT service management systems.
- External technology catalogues.
- Additional architecture data sources.

These integrations are outside the initial implementation scope.

They may be introduced through controlled integration boundaries when
approved requirements justify them.

## 11. Deployment Architecture

See [Deployment Architecture Diagram](diagrams/deployment-architecture.md).

The initial self-hosted topology consists of Docker Compose services for:

- React frontend.
- Java 25 / Spring Boot backend.
- PostgreSQL.

The database uses a persistent Docker volume or equivalent host-backed
storage.

The initial environment must start without cloud-provider services.

### 11.1 Backend Instances

NFR-005 permits multiple complete backend instances for horizontal capacity.

Backend instances share PostgreSQL as their system of record.

The initial architecture assumes that backend instances do not depend
on process-local mutable state for durable application functionality.

Authentication and authorization context must be available independently
of a particular backend instance.

AI conversation context must be persisted in PostgreSQL or provided
explicitly as part of the request.

Server-local session storage is not part of the initial architecture.

Multiple backend instances are complete application instances.

Independent module deployment and per-module scaling are not supported
initial deployment models.

The initial deployment does not require Kubernetes or mandatory
load-balancer infrastructure.

### 11.2 Database Persistence

PostgreSQL data must survive container restarts and recreation.

Persistent Docker volumes or equivalent host-backed storage provide
database persistence.

Database backup and restoration must be addressed independently of
container lifecycle management.

### 11.3 Backup and Recovery

NFR-016 requires documented and reproducible backup and recovery
procedures for persistent architecture information.

#### 11.3.1 Responsibilities

The deployment administrator is responsible for:

- Ensuring regular PostgreSQL backups.
- Preserving deployment configuration required for restoration.
- Maintaining documented backup and recovery procedures.
- Performing periodic restoration exercises.
- Verifying the integrity and availability of restored data.

The application itself does not introduce a dedicated backup
management subsystem.

#### 11.3.2 Backup Scope

The backup scope includes:

- PostgreSQL persistent data.
- Database schema and required database configuration.
- Docker Compose deployment configuration.
- Application configuration required for restoration.

Sensitive credentials and secrets must be handled securely
and must not be stored in ordinary configuration backups
without appropriate protection.

#### 11.3.3 Recovery Procedures

The deployment documentation must describe:

1. How PostgreSQL backups are created.
2. Where backup artifacts are stored.
3. How deployment configuration is restored.
4. How PostgreSQL data is restored.
5. How the application is restarted and verified.
6. How successful recovery is confirmed.

Restoration procedures must be reproducible and periodically
tested.

#### 11.3.4 Operational Targets

Specific backup retention periods, Recovery Time Objectives
(RTO) and Recovery Point Objectives (RPO) remain project-level
operational decisions.

These targets must be established before production deployment.

#### 11.3.5 Infrastructure Constraints

The initial implementation does not require:

- Dedicated backup infrastructure.
- Database replication.
- Automated failover.
- High availability infrastructure.
- Kubernetes-based backup orchestration.

Backup and recovery remain deployment responsibilities
rather than independent application capabilities.

## 12. Operational Architecture

### 12.1 Health and Readiness

The backend should expose health information suitable for container
deployment.

Health checks should distinguish application health from PostgreSQL
availability.

### 12.2 Logging

The application should emit structured logs containing correlation
and operational context.

Sensitive architecture information, credentials and secrets must not
be logged unnecessarily.

### 12.3 Metrics

Initial operational metrics should include:

- Request count and latency.
- Error rates.
- Database connection status.
- Dependency analysis execution time.

### 12.4 Tracing

NFR-026 makes distributed tracing optional.

OpenTelemetry remains a potential future instrumentation capability.

Distributed tracing is not required to block the initial deployment.

### 12.5 Testing and Delivery

The CI pipeline should cover:

- Backend compilation and tests.
- Frontend build and tests.
- Container builds.
- Basic quality checks.
- Automated architecture boundary verification.

Testcontainers may be used for PostgreSQL integration tests.

### 12.6 Runtime Verification

Detailed implementation design must verify:

- Database connection pool limits.
- Graceful application shutdown.
- Restart recovery.
- Health dependency reporting.
- Backend instance independence.
- Shared-state behavior.

These are implementation verification responsibilities rather than
additional infrastructure requirements.

## 13. Quality Attribute Realization

| Quality attribute | Architectural realization |
|---|---|
| Correctness | Explicit domain relationships, validation and transactional updates |
| Explainability | Dependency paths, analysis metadata and retained results |
| Modularity | One modular monolith with explicit module interfaces |
| Maintainability | Explicit module responsibilities, aggregate ownership, directed dependencies, public application interfaces and automated architecture tests |
| Security | Server-side RBAC, least privilege and auditability |
| Availability | Core functions independent of external AI availability |
| Scalability | Complete backend instance replication and shared PostgreSQL |
| Performance | PostgreSQL indexes, bounded traversal and representative benchmark datasets |
| Interoperability | REST/OpenAPI and CSV/JSON integration boundaries |
| Portability | Docker-based self-hosted deployment and externalized configuration |
| Observability | Structured logs, health endpoints and relevant metrics |
| Extensibility | Domain model and integration adapters designed for incremental extension |

## 14. Architecture Decisions

### 14.1 Accepted Decisions

The following architecture decisions are accepted and remain unchanged.

| ADR | Decision |
|---|---|
| ADR-001 | Modular monolith |
| ADR-002 | PostgreSQL as initial system of record |
| ADR-003 | Backend-controlled optional AI integration |
| ADR-004 | Single-tenant deployment |
| ADR-005 | Java 25 / Spring, React / TypeScript, PostgreSQL, Docker, Maven, npm and GitHub Actions |
| ADR-006 | RBAC with exactly four predefined roles |
| ADR-007 | Sequential architecture data versioning and impact analysis metadata/result retention |

### 14.2 Proposal-Only Items

The following details remain implementation proposals:

- Concrete module package structures.
- Public application interface contracts.
- REST API conventions and resource models.
- Concrete CSV and JSON import schemas.
- Import duplicate and conflict-resolution rules.
- Database backup and restore procedures.
- Observability implementation details.
- Specialized component attributes.
- Exact traversal limits and benchmark datasets.
- Detailed authentication state implementation.
- Concrete module package and interface boundaries.

These proposals do not independently change accepted ADRs.

Any change to an accepted architectural decision requires the appropriate
ADR review and approval process.

## 15. Architecture Risks and Open Questions

| Item | Status | Risk or question |
|---|---|---|
| Module ownership | Defined architecturally | Public application interface contracts remain to be designed |
| Transaction coordination | Defined architecturally | Detailed application service implementation remains open |
| Authorization | Accepted by ADR-006 | Verify role matrix alignment with operations |
| Data versioning | Accepted by ADR-007 | Sequential versions do not reconstruct complete historical states |
| NFR-002 reference dataset | Defined architecturally | Initial dataset size, traversal profile and verification conditions are documented in Section 15.1 |
| Horizontal scaling state | Resolved architecturally | Runtime implementation and verification remain open |
| AI conversation context | Resolved architecturally | PostgreSQL persistence or request-explicit implementation remains open |
| API conventions | Open | Versioning, pagination, filtering and error formats need definition |
| Import matching rules | Open | Duplicate identity and conflicting imported records require explicit rules |
| Relationship temporal validity | Open domain question | FR-008 permits validity metadata; exact semantics require clarification |
| Ownership cardinality | Open domain question | Multiple ownership assignments and temporal semantics require clarification |
| Technology identity | Open domain question | Reusable technology catalogue requirements remain unresolved |
| Backup objectives | Open operational decision | RTO, RPO and retention targets need project-owner decisions |
| External AI data policy | Open implementation policy | Transmission configuration and authorization boundaries require explicit controls |
| Graph traversal performance | Pending verification | PostgreSQL traversal must meet NFR-002 against the reference benchmark profile |
| Requirements traceability | Incomplete | Individual FR, UC and NFR mappings remain necessary |
| Kubernetes and HA | Deferred | Not required for Phase 1 |
| Module dependency enforcement | Proposed | Package boundaries, public interfaces and automated architecture tests must enforce module ownership |
| Cross-module transaction coordination | Proposed | Spring transaction boundaries must preserve aggregate ownership and architecture version consistency |
| Read-oriented module boundaries | Proposed | Visualization and Search must not become an alternative owner of authoritative architecture data |

Unresolved questions must not be silently converted into implementation
assumptions.

### 15.1 Dependency and Impact Analysis Benchmark

The initial performance verification of dependency and impact analysis
uses the following reference benchmark profile.

#### Reference Dataset

The reference dataset contains at least:

- 1,000 architecture components.
- 5,000 architecture relationships.

The dataset must contain a representative distribution of component
types and relationship types supported by the initial domain model.

Relationships must include the dependency types used by the initial
traversal semantics:

- Depends On
- Uses
- Calls
- Accesses

The dataset must also contain relationship types that are excluded
from dependency traversal.

#### Traversal Profile

The initial benchmark evaluates:

- Direct dependency analysis.
- Transitive dependency analysis.
- Impact analysis.
- Relationship direction and dependency semantics.
- Traversal with a maximum depth of five relationship levels.

The traversal depth is a benchmark parameter and does not establish
a general domain restriction on architecture relationships.

#### Performance Target

The benchmark must verify the NFR-002 target:

- At least 95% of standard dependency analysis requests must complete
  within 2 seconds.

Performance measurements must include the complete backend analysis
operation, excluding unrelated client-side rendering.

#### Verification Conditions

Performance verification must:

- Use a reproducible synthetic reference dataset.
- Record the dataset size and traversal parameters.
- Record the benchmark environment and relevant hardware configuration.
- Include sufficient repeated requests to calculate the 95th percentile.
- Evaluate query performance and traversal behavior.
- Record benchmark results and deviations from the target.

Load testing must additionally evaluate behavior under concurrent
requests.

The benchmark profile establishes an initial verification baseline.
It does not represent maximum supported system capacity.

The reference dataset and traversal parameters may be revised
when representative implementation data becomes available.

## 16. Requirements Traceability

The detailed requirements traceability document is not yet complete.

The following category-level mappings provide an initial overview of
architectural realization and identify remaining gaps.

| Requirement area | Architectural realization | Traceability status |
|---|---|---|
| FR-001–FR-005 landscape | Landscape and search modules; PostgreSQL | Direct; detailed UC mapping incomplete |
| FR-006–FR-009 relationships | Relationships module and domain validation | Direct; detailed UC mapping incomplete |
| FR-010–FR-014 visualization | Frontend and Visualization/Search module | Direct |
| FR-015–FR-022 impact analysis | Dependency/Impact module and ADR-007 records | Direct; benchmark parameters incomplete |
| FR-023–FR-027 lifecycle | Governance and Lifecycle module | Direct |
| FR-045 business capabilities | Architecture Component classification and governance context | Direct |
| FR-028–FR-032 imports | Import/Integration adapter boundary | Direct; import schemas remain open |
| FR-033–FR-037 AI | AI module and provider adapter | Direct; provider behavior test design incomplete |
| FR-038–FR-041 access | Identity/Access module and ADR-006 | Direct |
| FR-042–FR-044 history | Change History/Provenance module and ADR-007 | Direct |
| FR-046–FR-048 recommendations | Recommendations module | Direct; detailed persistence design remains open |
| NFR-001–NFR-006 performance/scalability | Backend, PostgreSQL and container deployment | Realized conceptually; benchmarks not yet available |
| NFR-007–NFR-012 security | Backend authentication/authorization and configuration handling | Direct |
| NFR-013–NFR-016 integrity/recovery | PostgreSQL transactions, versioning and backup procedures | Partially defined; backup targets open |
| NFR-017–NFR-019 availability/restart | Optional AI isolation and container health | AI degradation addressed; HA deferred |
| NFR-020–NFR-023 maintainability | Modular monolith, architecture tests and CI | Direct |
| NFR-024–NFR-026 observability | Logging, metrics and optional tracing | Partially defined |
| NFR-027–NFR-029 UX/accessibility | Frontend and graph visualization | Requirements established; implementation details remain open |
| NFR-030–NFR-032 interoperability | REST/OpenAPI and integration adapters | Standards selected; conventions incomplete |
| NFR-033–NFR-036 deployment | Docker Compose and externalized configuration | Direct; operational backup details remain open |
| NFR-037–NFR-039 privacy/data | Landscape scoping and AI data controls | Direct; detailed operational policy incomplete |

The mappings in this section provide an initial architectural overview.
They do not constitute complete requirements traceability.

Individual FR, UC and NFR mappings must be established before final
Architecture Blueprint approval.

### 16.1 Requirements Requiring Further Architectural or Implementation Detail

- NFR-002 lacks an agreed reference dataset and traversal depth.
- NFR-005 requires implementation verification of stateless backend
  behavior and shared-state handling.
- NFR-016 lacks RTO, RPO and retention targets.
- FR-022 is addressed by ADR-007, but exact historical rerun limitations
  must remain explicit.
- FR-031 and import duplicate/conflict rules require detailed design.
- NFR-030–NFR-032 require API and exchange-format conventions.
- NFR-039 requires an explicit AI transmission configuration policy.

### 16.2 Architecture Elements Without Clear Requirement Justification

No proposed initial module is currently known to lack requirement support.

Detailed module boundaries must remain justified by domain responsibility
or approved use cases.

API conventions, observability tooling and backup procedures are quality
realization details rather than independent architecture products.

## 17. Approval and Status

This document defines the proposed initial Cognigraph architecture.

The accepted ADR-001 through ADR-007 decisions remain authoritative.

The Blueprint does not introduce new accepted architectural decisions.

Before final approval, the following activities must be completed:

1. Verify consistency with the approved requirements and use cases.
2. Verify module ownership against the Aggregate Design.
3. Review public application interface boundaries.
4. Verify transaction coordination and architecture version consistency.
5. Verify the four architecture diagrams against the Blueprint.
6. Complete individual requirements traceability.
7. Establish the initial backup and restoration responsibility.
8. Resolve remaining blocking findings from the architecture review.
9. Obtain explicit architecture approval.

Until these activities are completed, the document remains Proposed.