# Cognigraph Conceptual Domain Model

**Version:** 1.0
**Status:** Proposed
**Project:** Cognigraph

## 1. Purpose

This document defines the conceptual domain model of Cognigraph.

It describes the principal domain concepts, their relationships,
business rules and invariants independently of database schemas,
programming languages, APIs and infrastructure.

The model establishes the conceptual foundation for subsequent
domain design, aggregate identification and application architecture.

The shared terminology is defined in the
[Cognigraph Domain Glossary](domain-glossary.md).

### 1.1 Modeling Principles

The domain model follows these principles:

- Business concepts are independent of technical implementation.
- Architecture components and relationships are authoritative domain facts.
- Relationships have explicit direction and semantics.
- Domain ownership and organizational responsibility are distinguishable.
- Historical changes and architecture versions are separate concepts.
- Analysis results retain their original execution context.
- AI-generated interpretations are advisory and never authoritative.
- Domain invariants must remain consistent across successful modifications.

### 1.2 Traceability Classification

Domain concepts are classified as follows:

- **Confirmed:** Directly established by approved requirements or accepted ADRs.
- **Derived:** A necessary conceptual interpretation of confirmed requirements.
- **Proposed:** A useful domain concept that does not introduce an independently approved requirement.

## 2. Domain Overview

Cognigraph manages one organizational Architecture Landscape per deployment.

The domain consists of six principal areas:

1. Architecture Landscape Management.
2. Business and Technology Architecture.
3. Governance and Ownership.
4. Architecture History and Provenance.
5. Dependency Analysis and Recommendations.
6. Identity and Access Management.

### 2.1 Main Domain Concepts

| Domain Area | Concepts |
|---|---|
| Architecture | Architecture Landscape, Architecture Component, Component Type, Architecture Relationship, Relationship Type |
| Business | Business Capability, Business Application |
| Technology | Technology, Technology Association |
| Governance | Team, Ownership, Lifecycle, Governance |
| History | Architecture Version, Architecture Change, Change History, Provenance |
| Analysis | Impact Analysis, Analysis Execution, Analysis Result, Dependency Path, Affected Element |
| Recommendations | Recommendation, Supporting Evidence, Review Decision |
| Access | User, Role |

## 3. Architecture Landscape

### 3.1 Definition

An Architecture Landscape represents the organizational enterprise
architecture managed by one Cognigraph deployment.

It provides the scope for architecture components, relationships,
governance information, dependency analysis and recommendations.

### 3.2 Characteristics

An Architecture Landscape:

- Contains architecture components.
- Contains architecture relationships.
- Provides the scope for architecture versioning.
- Is managed by authorized users.
- Represents one organizational landscape.
- Is not a multi-tenant domain concept.

### 3.3 Identity and Scope

The initial domain model treats the landscape as the scope of one
deployment rather than requiring an independently managed landscape
catalogue.

A separate named landscape entity is not required by the initial
requirements.

The landscape may have a logical identity for versioning and
architecture data management.

## 4. Architecture Components

### 4.1 Definition

An Architecture Component represents an identifiable element
of the enterprise architecture.

Components are the principal subjects of architecture management,
relationships, ownership, lifecycle assessment and dependency analysis.

### 4.2 Component Types

The initial component types are:

- Application
- Service
- Database
- Interface
- Team
- Business Capability
- Infrastructure Resource

Component types classify architecture components.

A component has common attributes and may have specialized attributes
depending on its type.

The exact specialized attributes are established during detailed
domain design.

### 4.3 Component Identity

Every Architecture Component:

- Has a unique identifier within its landscape.
- Has a name.
- Has exactly one component type.
- Belongs to exactly one landscape.
- May participate in multiple relationships.
- May have ownership information.
- May have lifecycle information.
- May have technology associations.

### 4.4 Business Application

Business Application is a specialized Architecture Component.

It represents an enterprise application managed within the landscape.

A Business Application may:

- Depend on other applications.
- Communicate with services.
- Access databases.
- Expose interfaces.
- Support business capabilities.
- Run on infrastructure resources.
- Use technologies.
- Have ownership and lifecycle information.

### 4.5 Technical Architecture Components

Services, databases, interfaces and infrastructure resources are
architecture components participating in the enterprise architecture.

Application Component is a conceptual grouping of technical
architecture elements rather than an independent entity or
mandatory inheritance level.

This distinction prevents domain terminology from becoming
coupled to software implementation structures.

## 5. Organizational Domain

### 5.1 Team

Team represents an organizational group responsible for architecture components or architecture information.

Team is an independent organizational domain concept.

It is distinct from Architecture Components and does not represent a technical component merely because it participates in ownership relationships.

A Team may:

- Own architecture components.
- Participate in governance responsibilities.
- Be referenced by architecture changes.
- Have a name and organizational description.

Every Application must have exactly one primary owning Team, regardless of the size of that Team.

Additional supporting Team assignments are optional.

Team identity and lifecycle are managed independently of Architecture Components.

### 5.2 Ownership

Ownership represents the responsibility relationship between an organizational Team and an Architecture Component.

The initial model supports Team ownership.

Ownership information may include:

- Owner Team identifier.
- Target component identifier.
- Responsibility type, distinguishing primary and supporting ownership.
- Assignment information.
- Optional validity period.

Ownership rules:

- Every Application must have exactly one primary owning Team.
- An Application may have zero or more supporting Teams.
- A Team may own multiple Architecture Components.
- Ownership assignments must reference existing Teams and Architecture Components.
- Primary and supporting ownership responsibilities must remain distinguishable.
- Ownership changes must preserve the applicable ownership invariants.

Ownership history is represented through recorded architecture changes.

Full historical ownership reconstruction is not guaranteed.

## 6. Architecture Relationships

### 6.1 Definition

An Architecture Relationship represents a directed or semantically
typed connection between two Architecture Components.

It expresses dependencies, communication, ownership, realization,
deployment and other architectural connections.

### 6.2 Relationship Attributes

An Architecture Relationship has:

- Unique identity.
- Source component.
- Target component.
- Relationship type.
- Optional description.
- Optional metadata.
- Optional validity information.

Validity information is optional and descriptive in the initial
implementation.

It does not establish mandatory temporal behavior or require
historical reconstruction of relationship states.

### 6.3 Relationship Types

Initial relationship concepts include:

- Depends On
- Uses
- Calls
- Accesses
- Communicates With
- Runs On
- Implements
- Supports
- Owns

Relationship types define the semantic meaning of connections.

### 6.4 Relationship Constraints

The following domain rules apply:

1. Source and target components must exist.
2. Both components must belong to the same landscape.
3. Every relationship has exactly one source and one target.
4. Relationship types must be recognized.
5. Relationship direction is significant.
6. Invalid references and relationship types are rejected.
7. Circular relationships are permitted unless a specific domain rule prohibits them.
8. Duplicate relationships follow explicit identity and uniqueness rules.

### 6.5 Dependency Semantics

Not every architecture relationship represents a dependency.

The initial dependency traversal semantics include:

- Depends On
- Uses
- Calls
- Accesses

The following relationship examples are not included in dependency
traversal:

- Runs On
- Implements
- Supports

Dependency analysis must respect relationship semantics and direction.

The exact relationship catalogue and allowed source/target component
combinations are part of detailed domain design.

### 6.6 Temporal Validity

Architecture Relationships may contain optional validity information.

For the initial implementation:

- Validity information is optional.
- No mandatory valid-time or transaction-time model is introduced.
- Validity information is retained as relationship metadata.
- Dependency traversal and impact analysis do not apply
  temporal filtering based on validity information.
- Historical architecture analysis continues to follow
  the architecture version and retained analysis metadata
  defined by the architecture versioning model.

Enforceable temporal relationship semantics, including
time-dependent dependency traversal, are deferred.

Any future introduction of temporal behavior must be
supported by approved requirements and corresponding
domain and architecture changes.

## 7. Business Capabilities

### 7.1 Definition

Business Capability represents an organizational ability that
contributes to business outcomes.

A Business Capability is an Architecture Component.

### 7.2 Relationships

Applications may support or implement business capabilities through
explicit architecture relationships.

The model supports:

- One application supporting multiple capabilities.
- One capability being supported by multiple applications.

The relationship semantics must distinguish implementation from
business support.

Capability hierarchies are not required by the initial domain model.

## 8. Technology Architecture

### 8.1 Technology

Technology represents a technology used by an Architecture Component.

Examples include:

- Programming platforms.
- Runtime platforms.
- Database technologies.
- Infrastructure technologies.

Technology information supports lifecycle assessment and technology
governance.

### 8.2 Technology Association

Technology Association connects an Architecture Component with
a Technology.

It may contain:

- Technology identity or name.
- Category.
- Version.
- Lifecycle status.
- Support status.
- Additional association-specific information.

Whether Technology is represented by a reusable catalogue entity
or a component-specific value is determined during detailed
domain design.

### 8.3 Technology Lifecycle

Technology lifecycle information describes whether a technology
is supported, approaching end of life or unsupported.

The initial domain model distinguishes technology lifecycle
from application lifecycle.

## 9. Lifecycle Management

### 9.1 Application Lifecycle

Application lifecycle describes the management state of an
application.

The initial lifecycle states are:

- Planned
- Active
- Under Review
- Deprecated
- Retired

### 9.2 Technology Lifecycle

Technology lifecycle describes the support status of a technology.

Typical classifications include:

- Supported
- End of Life
- Unsupported

The exact technology lifecycle vocabulary may depend on the
information source.

### 9.3 Lifecycle Transitions

A lifecycle transition represents a change from one lifecycle
state to another.

Lifecycle information distinguishes:

- Current lifecycle state.
- Recorded lifecycle changes.
- Historical lifecycle context.

Lifecycle changes are recorded through architecture change history.

A separate lifecycle event entity is not required by the initial
conceptual model.

## 10. Governance

Governance represents architecture information used to assess
ownership, lifecycle, technology status and organizational
architecture responsibilities.

It brings together:

- Architecture Components.
- Architecture Relationships.
- Ownership.
- Lifecycle.
- Technology Associations.
- Governance information.

Governance does not imply a complete automated compliance
or policy-enforcement framework.

Formal policy catalogues and standards-management entities
are outside the initial domain scope unless requirements
are expanded.

## 11. Architecture History and Versioning

### 11.1 Architecture Version

Architecture Version identifies a monotonically increasing
logical state of the Architecture Landscape.

ADR-007 establishes:

- Sequential architecture version identifiers.
- Advancement after successful architecture modifications.
- No advancement for read operations.
- No advancement for failed transactions.
- One version advancement for multiple modifications within
  one transaction.

An Architecture Version identifies a logical state.

It does not represent a complete architecture snapshot.

### 11.2 Architecture Change

Architecture Change records a modification affecting architecture
information.

It may affect:

- Architecture Components.
- Architecture Relationships.
- Ownership.
- Lifecycle.
- Technology Associations.
- Governance information.

A change record contains relevant information such as:

- Operation type.
- Affected domain object.
- Timestamp.
- Responsible user where available.
- Previous values where relevant.
- New values where relevant.
- Associated architecture version.

### 11.3 Change History

Change History represents the ordered collection of recorded
architecture changes.

It supports the explanation of:

- Who changed architecture information.
- What information was changed.
- When the change occurred.
- Which architecture version resulted.

Change History is distinct from formal architecture approval.

### 11.4 Provenance

Provenance describes the origin of architecture information.

Examples include:

- Manual maintenance.
- CSV import.
- JSON import.
- External source systems.

Provenance answers:

"Where did this information originate?"

Change History answers:

"What modification occurred?"

These concepts are related but not interchangeable.

### 11.5 Historical Scope

The initial model supports historical explanation through
change records, architecture versions and retained analysis results.

It does not guarantee:

- Complete historical state reconstruction.
- Arbitrary historical queries.
- Historical rollback.
- Complete architecture snapshots.

This limitation is consistent with ADR-007.

## 12. Dependency and Impact Analysis

### 12.1 Impact Analysis

Impact Analysis evaluates potentially affected architecture
elements when a component becomes unavailable or is planned
for modification.

It uses architecture relationships and deterministic traversal.

Analysis does not modify authoritative architecture information.

### 12.2 Analysis Execution

Analysis Execution represents one invocation of a dependency
or impact analysis.

It records:

- Initiating user.
- Execution timestamp.
- Architecture version.
- Impact subject.
- Analysis type.
- Traversal parameters.
- Relevant relationship types.
- Relevant component-type filters.
- Optional change description.
- Analysis result reference.

### 12.3 Analysis Types

The initial impact analysis types are:

- Operational Impact.
- Change Impact.

### 12.4 Analysis Result

Analysis Result contains the outcome of an analysis.

It may include:

- Impact subject.
- Affected components.
- Direct and indirect impact classification.
- Relationship paths.
- Relationship types.
- Available criticality information.
- Analysis limitations.

An Analysis Result remains associated with its original
Analysis Execution.

It must not silently change when the current architecture
changes.

### 12.5 Dependency Path

Dependency Path represents an ordered sequence of architecture
relationships connecting the analysis subject with an affected
component.

A path provides an explanation for why a component was identified
as potentially affected.

### 12.6 Affected Element

Affected Element represents an Architecture Component identified
by an analysis result.

It may include:

- Component reference.
- Impact classification.
- Relationship path.
- Available ownership context.
- Available criticality information.

Impact results represent potential impacts, not guaranteed
business consequences.

## 13. AI-Assisted Architecture Intelligence

AI functionality is optional and backend-controlled.

The domain distinguishes deterministic architecture information
from AI-generated interpretation.

### 13.1 Deterministic Analysis

Backend domain services remain responsible for:

- Architecture retrieval.
- Relationship traversal.
- Dependency analysis.
- Impact calculation.
- Analysis result creation.

### 13.2 AI Interpretation

AI may:

- Interpret natural-language questions.
- Summarize architecture information.
- Explain deterministic analysis results.
- Formulate advisory recommendations.
- Reference supporting architecture evidence.

### 13.3 AI Restrictions

AI must not:

- Become the authoritative source of architecture facts.
- Replace deterministic dependency traversal.
- Modify architecture components or relationships.
- Independently approve architecture recommendations.
- Present speculative interpretations as verified architecture facts.

AI-generated explanations remain distinguishable from
deterministic analysis results.

## 14. Recommendation Management

### 14.1 Recommendation

Recommendation represents an advisory architecture improvement
derived from architecture information, analysis results or
optional AI assistance.

A Recommendation may reference:

- Architecture Components.
- Architecture Relationships.
- Analysis Executions.
- Supporting Evidence.
- Explanatory information.

### 14.2 Review Decision

Review Decision represents a human decision concerning
a Recommendation.

The initial proposed decision values are:

- Accepted
- Rejected
- Deferred
- Implemented

A review decision records:

- Recommendation.
- Decision.
- Responsible user.
- Decision timestamp.
- Optional comments.

### 14.3 Recommendation Lifecycle

Recommendation acceptance does not automatically modify
architecture data.

Implementation of a recommendation may require a separate
architecture modification.

Recommendation review and architecture change remain separate
domain responsibilities.

## 15. Identity and Access

### 15.1 User

User represents an authenticated person interacting with Cognigraph.

A User has exactly one assigned Role.

Users may:

- Modify architecture information according to permissions.
- Perform dependency and impact analysis.
- Review recommendations.
- Manage governance information.
- Perform administrative operations according to their role.

### 15.2 Role

ADR-006 establishes exactly four predefined roles:

- Administrator
- Enterprise Architect
- Architect
- Viewer

Roles determine which operations a user may perform.

Authorization is enforced by backend application services
and protected operations.

Custom roles, multiple roles per user and resource-level
permissions are outside the initial scope.

## 16. Conceptual Domain Relationships

The following diagram illustrates the principal domain associations.

```mermaid
flowchart TD
    Landscape["Architecture Landscape"]
    Component["Architecture Component"]
    ComponentType["Component Type"]
    Relationship["Architecture Relationship"]
    RelationshipType["Relationship Type"]

    Team["Team"]
    Ownership["Ownership"]

    Capability["Business Capability"]
    Application["Business Application"]

    Technology["Technology"]
    TechAssociation["Technology Association"]
    Lifecycle["Lifecycle"]

    Version["Architecture Version"]
    Change["Architecture Change"]
    Provenance["Provenance"]

    Execution["Analysis Execution"]
    Analysis["Impact Analysis"]
    Result["Analysis Result"]
    Path["Dependency Path"]

    Recommendation["Recommendation"]
    Review["Review Decision"]

    User["User"]
    Role["Role"]

    Landscape --> Component
    Landscape --> Relationship

    Component --> ComponentType

    Relationship --> RelationshipType
    Relationship --> Component
    Relationship --> Component

    Team --> Ownership
    Ownership --> Component

    Application --> Capability

    Component --> TechAssociation
    Technology --> TechAssociation

    Component --> Lifecycle
    TechAssociation --> Lifecycle

    Landscape --> Version
    Change --> Version
    Change --> Provenance

    Execution --> Version
    Execution --> User
    Execution --> Analysis
    Execution --> Result

    Result --> Path
    Result --> Component

    Recommendation --> Execution
    Recommendation --> Component
    Recommendation --> Review

    Review --> User

    User --> Role
```
The diagram represents conceptual associations rather than implementation dependencies or database relationships.

## 17. Domain Invariants

### 17.1 Architecture Invariants

- Every component belongs to exactly one landscape.
- Every relationship belongs to exactly one landscape.
- Relationship source and target components exist.
- Both relationship endpoints belong to the same landscape.
- Every relationship has exactly one source and one target.
- Relationship types must be valid.
- Relationship direction is significant.
- Circular relationships are permitted unless prohibited by a specific domain rule.

### 17.2 Ownership and Governance Invariants

- Ownership references an identifiable owner.
- Ownership references an identifiable architecture component.
- Governance information must reference relevant architecture facts.
- Lifecycle information must use recognized lifecycle states.

### 17.3 History Invariants

- Successful architecture modifications advance the architecture version.
- Read operations do not advance the architecture version.
- Failed transactions do not advance the architecture version.
- Multiple modifications within one transaction advance the version once.
- Change history and version advancement remain consistent.
- Historical analysis records retain their original execution context.

### 17.4 Analysis Invariants

- Analysis uses authoritative architecture information.
- Analysis execution identifies its architecture version.
- Analysis results remain associated with their original execution.
- Direct and indirect impacts are distinguishable.
- Analysis does not modify architecture data.
- AI interpretation does not replace deterministic analysis.

### 17.5 Recommendation Invariants

- Recommendations are advisory.
- Review decisions are attributable to users.
- Recommendation acceptance does not automatically modify architecture.
- Implemented recommendations require separate architecture changes where architecture information is modified.

### 17.6 Access Invariants

- Every user has exactly one predefined role.
- Authorization is enforced server-side.
- Frontend presentation does not constitute authorization.

## 18. Important Domain Cardinalities

| Association | Cardinality |
|---|---|
| Landscape to Architecture Component | 1 to 0..* |
| Landscape to Architecture Relationship | 1 to 0..* |
| Component to Component Type | * to 1 |
| Relationship to Source Component | * to 1 |
| Relationship to Target Component | * to 1 |
| Team to Ownership | 1 to 0..* |
| Ownership to Architecture Component | * to 1 |
| Application to Business Capability | 0..* to 0..* |
| Component to Technology Association | 1 to 0..* |
| Technology to Technology Association | 1 to 0..* |
| Architecture Version to Analysis Execution | 1 to 0..* |
| Analysis Execution to Analysis Result | 1 to 1 |
| Analysis Result to Affected Element | 1 to 0..* |
| Analysis Result to Dependency Path | 1 to 0..* |
| User to Role | * to exactly 1 |
| Recommendation to Review Decision | 1 to 0..* |

These cardinalities describe the conceptual domain and do not prescribe database implementation.

## 19. Temporal Concepts

The domain distinguishes four temporal concepts.

| Concept | Meaning |
|---|---|
| Valid Time | When a relationship or fact is true in the modeled enterprise |
| Transaction Time | When Cognigraph records and commits a fact |
| Analysis Time | When an analysis execution occurs |
| Architecture Version | The logical architecture state associated with a modification or analysis |

These concepts must not be conflated.

Relationship validity periods are optional domain metadata under FR-008.

The initial architecture does not require bitemporal persistence or complete historical reconstruction.

## 20. Domain Scope and Limitations

The initial domain model does not require:

- Multiple organizational landscapes per deployment.
- Multi-tenancy.
- Custom authorization roles.
- Complete architecture snapshots.
- Historical rollback.
- Complete historical state reconstruction.
- Formal automated compliance enforcement.
- A mandatory reusable technology catalogue.
- Complex lifecycle event management.
- Automated implementation of recommendations.
- AI-controlled architecture modifications.

These capabilities may be considered if future approved requirements justify them.

## 21. Requirements and Architecture Traceability

| Domain Area | Requirements and Use Cases | Architecture Decisions |
|---|---|---|
| Landscape and components | FR-001–FR-005, UC-001–UC-002 | ADR-001, ADR-002, ADR-004 |
| Relationships | FR-006–FR-009, UC-003–UC-005 | ADR-001, ADR-002 |
| Visualization and search | FR-010–FR-014, UC-004, UC-006 | ADR-001, ADR-005 |
| Impact analysis | FR-015–FR-022, UC-004–UC-005 | ADR-002, ADR-007 |
| Governance and lifecycle | FR-023–FR-027, UC-007–UC-009 | ADR-001 |
| Import and provenance | FR-028–FR-032, UC-013 | ADR-002, ADR-005 |
| AI assistance | FR-033–FR-037, UC-010–UC-011 | ADR-003 |
| Identity and access | FR-038–FR-041 | ADR-004, ADR-005, ADR-006 |
| History and provenance | FR-042–FR-044, UC-012 | ADR-007 |
| Business capabilities | FR-045, UC-008 | ADR-001 |
| Recommendations | FR-046–FR-048, UC-011 | ADR-003 |

Detailed individual requirement mappings remain part of the Requirements Traceability artifact.

## 22. Relationship to Subsequent Design

This conceptual domain model establishes the foundation for subsequent architectural work.

The next design activities are:

- Identify domain aggregates and aggregate roots.
- Define aggregate invariants and consistency boundaries.
- Assign aggregate ownership to modular-monolith modules.
- Define public application interfaces.
- Establish cross-module transaction coordination.
- Derive persistence requirements from the approved domain model.
- Update the Architecture Blueprint accordingly.

The conceptual domain model does not prescribe database tables, Java classes, REST endpoints, repositories or package structures.

Those are subsequent design decisions.

## 23. Governing Documents

This document is subordinate to:

- Approved Product Vision and Problem Statement.
- Approved Functional Requirements.
- Approved Non-Functional Requirements.
- Approved Use Cases.
- Architecture Principles.
- ADR-001 through ADR-007.
- Cognigraph Domain Glossary.

No new functional requirements or accepted architecture decisions are introduced by this document.