# Cognigraph Aggregate Design

**Version:** 0.3
**Status:** Proposed
**Project:** Cognigraph

## 1. Purpose

This document defines the proposed domain aggregates and aggregate roots for Cognigraph.

It establishes:

- Aggregate boundaries.
- Aggregate root responsibilities.
- Aggregate ownership.
- Aggregate-level invariants.
- Domain invariants.
- Cross-aggregate consistency requirements.
- Transactional consistency expectations.
- Important domain cardinalities.
- Temporal concepts.
- Relationships between aggregates and modular-monolith modules.

The design derives from:

- Approved Product Vision and Problem Statement.
- Approved Functional Requirements.
- Approved Non-Functional Requirements.
- Approved Use Cases.
- Cognigraph Domain Glossary.
- Cognigraph Conceptual Domain Model.
- Cognigraph Domain Context.
- Architecture Principles.
- ADR-001 through ADR-007.

This document defines domain design constraints. It does not prescribe database tables, Java classes, REST endpoints, repository implementations or package structures.

## 2. Aggregate Design Principles

### 2.1 Domain Consistency

An aggregate defines a consistency boundary around domain information that must remain valid together.

An aggregate root controls access to the aggregate's internal state and protects its invariants.

### 2.2 Explicit Ownership

Every aggregate has one owning domain module.

Other modules must interact with it through explicitly defined public application interfaces.

### 2.3 Minimal Aggregate Boundaries

Aggregates should remain small and focused.

Concepts that do not require immediate transactional consistency should not automatically belong to the same aggregate.

### 2.4 Cross-Aggregate References

Aggregates reference other aggregates through stable identifiers.

They must not depend on direct access to another aggregate's internal state.

### 2.5 Transactional Consistency

Operations involving multiple aggregates must use explicit application-level transaction coordination.

The initial implementation uses PostgreSQL transactions within the modular monolith.

### 2.6 No Premature Infrastructure Decisions

Aggregate boundaries must not introduce unnecessary:

- Distributed transactions.
- Event sourcing.
- Graph databases.
- Bitemporal persistence.
- Microservices.
- Independent module deployment.

These are outside the accepted Phase 1 architecture.

## 3. Proposed Aggregate Overview

| Aggregate | Aggregate Root | Owning Module |
|---|---|---|
| Architecture Component | Architecture Component | Architecture Landscape |
| Architecture Relationship | Architecture Relationship | Relationships |
| Ownership | Ownership | Governance and Lifecycle |
| Technology Association | Technology Association | Governance and Lifecycle |
| Architecture Version | Architecture Version | Change History and Provenance |
| Architecture Change | Architecture Change | Change History and Provenance |
| Analysis Execution | Analysis Execution | Dependency and Impact Analysis |
| Recommendation | Recommendation | Recommendations |
| User | User | Identity and Access |

Not every conceptual domain concept requires an independent aggregate.

Team is an independent organizational domain concept but does not initially require its own aggregate. It is referenced by identifier in Ownership assignments.

Component Type, Relationship Type, Lifecycle State, Technology and Role may initially be represented as classifications or reference concepts rather than independent aggregates.

Their final persistence and identity requirements remain subject to detailed domain design.

### 3.1 Aggregate Ownership Rules

Every aggregate has exactly one owning domain module.

The owning module is responsible for:

- Maintaining aggregate state.
- Enforcing aggregate invariants.
- Controlling aggregate creation, modification and deletion.
- Exposing the necessary application interfaces to other modules.

Other modules must not directly modify aggregates outside their ownership.

Cross-module interactions use explicitly defined public application interfaces and stable aggregate identifiers.

Aggregate ownership does not imply exclusive responsibility for every business operation involving that aggregate. Application services may coordinate operations across multiple owning modules while preserving ownership boundaries.

## 4. Aggregate Definitions

### 4.1 Architecture Component Aggregate

**Aggregate Root:** Architecture Component  
**Owning Module:** Architecture Landscape

#### Responsibilities

- Maintain architecture component identity.
- Maintain common component attributes.
- Maintain component classification.
- Maintain component-specific information.
- Maintain component lifecycle information where assigned to the component domain.

#### Conceptual attributes

- Component identifier.
- Landscape identifier.
- Component name.
- Component type.
- Description.
- Component-specific attributes.
- Lifecycle information where applicable.

#### Component Classification

Applications are modeled as a specialized type of Architecture Component.

An Application does not have a separate aggregate or independent identity.

Application-specific attributes and management operations extend the common Architecture Component model without introducing a separate aggregate boundary.

Other architecture component types use the same aggregate and maintain their applicable type-specific attributes.

#### Invariants

1. Every component has exactly one identifier.
2. Every component belongs to exactly one architecture landscape.
3. Every component has exactly one valid component type.
4. Component identity remains stable during ordinary updates.
5. Invalid component classifications must be rejected.
6. Component modifications must preserve domain validity.

#### External references

The aggregate does not contain complete instances of:

- Architecture Relationships.
- Ownership records.
- Technology Associations.
- Analysis Results.
- Architecture Changes.

These are independently managed domain concepts.

#### Consistency boundary

Changes to one component must preserve that component's validity.

Changes involving relationships, ownership or architecture version advancement require application-level coordination.

### 4.2 Architecture Relationship Aggregate

**Aggregate Root:** Architecture Relationship  
**Owning Module:** Relationships

#### Responsibilities

- Maintain relationship identity.
- Maintain source and target component identifiers.
- Maintain relationship type.
- Maintain relationship metadata.
- Enforce relationship-specific domain rules.

#### Conceptual attributes

- Relationship identifier.
- Landscape identifier.
- Source component identifier.
- Target component identifier.
- Relationship type.
- Description.
- Provenance reference where applicable.
- Validity period where supported.
- Verification information where supported.
- Relationship criticality where applicable.

#### Invariants

1. Every relationship has exactly one source component.
2. Every relationship has exactly one target component.
3. Source and target identifiers must be valid.
4. Both endpoints must belong to the same architecture landscape.
5. Every relationship has exactly one valid relationship type.
6. Relationship direction is significant.
7. Invalid relationship types must be rejected.
8. Circular relationships are permitted unless a specific domain rule prohibits them.
9. Relationship criticality, when provided, must use a supported criticality level.

#### External references

The aggregate references Architecture Components by identifier.

It does not own component lifecycle, ownership or technology information.

#### Consistency boundary

Relationship-specific metadata and relationship type validity belong to this aggregate.

Existence and landscape membership of endpoint components require cross-aggregate validation.

Relationship creation and deletion must participate in architecture change recording and version advancement.

Validity periods are optional relationship metadata.

When supplied, validity information must be internally consistent.
A relationship without validity information remains valid within the architecture model.

Validity periods describe the modeled validity of a relationship and must not be confused with transaction time or architecture versioning.

Mandatory bitemporal persistence and historical state reconstruction are outside Phase 1.

Relationship criticality is optional metadata describing the significance of an architecture relationship.

Supported criticality levels are Low, Medium, High and Critical.

Criticality must not be confused with relationship type or actual business impact.

### 4.3 Ownership Aggregate

**Aggregate Root:** Ownership  
**Owning Module:** Governance and Lifecycle

#### Responsibilities

- Represent responsibility assignments between organizational Teams and Architecture Components.
- Identify the primary responsible Team.
- Identify additional supporting Teams where applicable.
- Identify the Architecture Component for which responsibility exists.
- Maintain ownership-related information and assignment history.

#### Conceptual attributes

- Ownership identifier.
- Owner Team identifier.
- Component identifier.
- Ownership type (Primary or Supporting).
- Effective validity information.

#### Invariants

1. Every ownership record references an identifiable Team.
2. Every ownership record references an identifiable Architecture Component.
3. Ownership assignments must belong to the correct landscape.
4. Every Application must have exactly one primary responsible Team.
5. Additional supporting Teams may be assigned where applicable.
6. Multiple simultaneous primary ownership assignments for the same Application are prohibited.
7. Ownership changes must be recorded in change history.
8. Previous ownership assignments must be retained as historical records.
9. Ownership history must not be confused with current ownership.

#### External references

- Architecture Component identifier.
- Team identifier.

#### Consistency boundary

An ownership assignment is independently managed.

Changes to ownership require coordinated change-history recording and architecture version advancement.

Every Application must have exactly one current primary responsible Team. Additional supporting Team assignments are optional.

Changes to primary responsibility must preserve the previous assignment as historical information.

Detailed temporal semantics remain subject to implementation design.

### 4.4 Technology Association Aggregate

**Aggregate Root:** Technology Association  
**Owning Module:** Governance and Lifecycle

#### Responsibilities

- Associate technologies with architecture components.
- Maintain component-specific technology information.
- Support technology lifecycle assessment.
- Preserve relevant technology association metadata.

#### Conceptual attributes

- Association identifier.
- Component identifier.
- Technology identity or name.
- Technology category.
- Technology version.
- Support status.
- Lifecycle information.

#### Invariants

1. Every technology association references an identifiable component.
2. Every association belongs to one architecture landscape.
3. Technology information must be sufficiently identifiable for lifecycle assessment.
4. Invalid technology lifecycle information must be rejected.
5. Changes must be recorded in architecture change history.

#### External references

Architecture Component is referenced by identifier.

Technology is initially treated as a conceptual reference or value rather than requiring a separate reusable catalogue aggregate.

#### Consistency boundary

Technology association information is independently managed.

A reusable technology catalogue may be introduced later if requirements establish shared identity and reuse semantics.

### 4.5 Architecture Version Aggregate

**Aggregate Root:** Architecture Version  
**Owning Module:** Change History and Provenance

#### Responsibilities

- Maintain the current logical architecture version.
- Ensure sequential version advancement.
- Provide the version identifier used by analysis executions.
- Coordinate version advancement with successful architecture modifications.

#### Conceptual attributes

- Landscape identifier.
- Current version number.
- Last advancement timestamp.

#### Invariants

1. Architecture versions increase monotonically.
2. Successful architecture modifications advance the version.
3. Read operations do not advance the version.
4. Failed transactions do not advance the version.
5. Multiple modifications within one transaction advance the version once.
6. Version advancement and corresponding architecture changes must commit consistently.

#### Consistency boundary

The Architecture Version is the consistency authority for version advancement.

It must not be interpreted as a complete historical architecture snapshot.

Historical state reconstruction is outside Phase 1.

### 4.6 Architecture Change Aggregate

**Aggregate Root:** Architecture Change  
**Owning Module:** Change History and Provenance

#### Responsibilities

- Record architecture modifications.
- Identify the responsible user where available.
- Identify affected architecture elements.
- Record operation type and timestamp.
- Preserve relevant previous and new values where required.
- Associate changes with an architecture version.

#### Conceptual attributes

- Change identifier.
- Operation type.
- Timestamp.
- Responsible user identifier.
- Affected entity identifier.
- Affected entity type.
- Previous values where relevant.
- New values where relevant.
- Architecture version identifier.
- Provenance reference where applicable.

#### Invariants

1. A committed architecture change must identify its operation type.
2. A change must identify the affected architecture element.
3. A change must be associated with the resulting architecture version.
4. Committed change records are immutable.
5. Change records must not be silently rewritten when current architecture data changes.
6. Failed transactions must not leave committed change records.

#### Consistency boundary

Each committed architecture modification must have corresponding change-history information.

The architecture modification, change record and version advancement must participate in the same transaction.

The aggregate records historical changes but does not provide complete historical state reconstruction.

### 4.7 Analysis Execution Aggregate

**Aggregate Root:** Analysis Execution  
**Owning Module:** Dependency and Impact Analysis

#### Responsibilities

- Record an analysis invocation.
- Maintain execution context.
- Associate an analysis with an architecture version.
- Retain the analysis result.
- Preserve the original analysis parameters.

#### Conceptual attributes

- Execution identifier.
- Initiating user identifier.
- Execution timestamp.
- Architecture version identifier.
- Impact subject identifier.
- Analysis type.
- Traversal depth.
- Relationship type filters.
- Component type filters.
- Optional change description.
- Analysis result.

#### Invariants

1. Every execution identifies its initiating user where authentication applies.
2. Every execution identifies the architecture version used.
3. Every execution identifies its analysis type.
4. Every execution identifies its impact subject.
5. Every execution preserves the material parameters used.
6. A completed execution retains its associated result.
7. Analysis does not modify authoritative architecture data.
8. An analysis result remains associated with its original execution.

#### Consistency boundary

Analysis execution metadata and its retained result belong to the same aggregate.

The aggregate references architecture components and versions by identifier.

It does not own or modify the architecture components and relationships used during analysis.

### 4.8 Recommendation Aggregate

**Aggregate Root:** Recommendation  
**Owning Module:** Recommendations

#### Responsibilities

- Maintain advisory architecture recommendations.
- Preserve supporting evidence references.
- Maintain recommendation review status.
- Record review decisions.
- Attribute human decisions to users.

#### Conceptual attributes

- Recommendation identifier.
- Recommendation type.
- Description.
- Supporting evidence references.
- Related component identifiers.
- Creation timestamp.
- Current review status.
- Review decision history.

#### Review Information

The Recommendation aggregate maintains:

- Current review status.
- Review decision history.
- Decision timestamp.
- Responsible user identifier.
- Optional review comments.

Review decisions are retained as historical records.

The current review status represents the latest applicable
review decision.

Previous review decisions must not be silently overwritten.

#### Invariants

1. Recommendations are advisory.
2. Recommendations must not modify architecture data automatically.
3. Review decisions must be attributable to users.
4. Recommendation status must follow the defined review lifecycle.
5. Accepting a recommendation does not automatically implement it.
6. Implementing a recommendation requires separate architecture modifications where architecture data changes.

#### Review lifecycle

- Proposed.
- Accepted.
- Rejected.
- Deferred.
- Implemented.

#### Consistency boundary

Recommendation information and its review lifecycle belong to this aggregate.

Architecture modifications resulting from an implemented recommendation remain the responsibility of the owning architecture modules.

### 4.9 User Aggregate

**Aggregate Root:** User  
**Owning Module:** Identity and Access

#### Responsibilities

- Represent an authenticated user.
- Maintain user identity information.
- Maintain exactly one assigned authorization role.
- Support authorization decisions.

#### Conceptual attributes

- User identifier.
- Identity reference.
- Assigned role.
- Account status where applicable.

#### Invariants

1. Every user has exactly one assigned role.
2. Only the four predefined roles are supported initially.
3. Invalid role assignments must be rejected.
4. Authorization must be enforced server-side.
5. Frontend presentation does not constitute authorization.

#### Initial roles

- Administrator.
- Enterprise Architect.
- Architect.
- Viewer.

#### Consistency boundary

User identity and assigned role belong to this aggregate.

Authentication credentials and external identity-provider integration are infrastructure concerns.

## 5. Concepts Without Independent Aggregates

| Concept | Proposed treatment | Reason |
|---|---|---|
| Architecture Landscape | Deployment-level scope | Single landscape per deployment |
| Component Type | Classification | No established independent lifecycle |
| Relationship Type | Classification | Controlled relationship semantics |
| Team | Reference concept | Independent team-management requirements remain limited |
| Business Capability | Architecture Component type | Reuses component identity and relationships |
| Technology | Reference/value concept | Reusable catalogue semantics unresolved |
| Lifecycle | Classification/value concept | Lifecycle states describe other domain concepts |
| Provenance | Metadata/reference information | No established independent lifecycle |
| Analysis Result | Part of Analysis Execution | Result belongs to its original execution |
| Affected Element | Analysis result information | No independent lifecycle |
| Dependency Path | Analysis result information | Explanation data |
| Review Decision | Part of Recommendation | Decision belongs to recommendation review lifecycle |
| Role | Classification | Four predefined roles under ADR-006 |

These classifications may be reconsidered if approved requirements establish independent identity, lifecycle or consistency needs.

## 6. Domain Invariants

### 6.1 Architecture Invariants

1. Every component belongs to exactly one landscape.
2. Every relationship belongs to exactly one landscape.
3. Relationship source and target components must exist.
4. Both relationship endpoints must belong to the same landscape.
5. Every relationship has exactly one source and one target.
6. Relationship types must be valid.
7. Relationship direction is significant.
8. Circular relationships are permitted unless prohibited by a specific domain rule.

### 6.2 Ownership and Governance Invariants

1. Ownership references an identifiable owner.
2. Ownership references an identifiable architecture component.
3. Governance information must reference relevant architecture facts.
4. Lifecycle information must use recognized lifecycle states.

### 6.3 History Invariants

1. Successful architecture modifications advance the architecture version.
2. Read operations do not advance the architecture version.
3. Failed transactions do not advance the architecture version.
4. Multiple modifications within one transaction advance the version once.
5. Change history and version advancement remain consistent.
6. Historical analysis records retain their original execution context.
7. Committed architecture change records are immutable.

### 6.4 Analysis Invariants

1. Analysis uses authoritative architecture information.
2. Analysis execution identifies its architecture version.
3. Analysis results remain associated with their original execution.
4. Direct and indirect impacts are distinguishable.
5. Analysis does not modify architecture data.
6. AI interpretation does not replace deterministic analysis.

### 6.5 Recommendation Invariants

1. Recommendations are advisory.
2. Review decisions are attributable to users.
3. Recommendation acceptance does not automatically modify architecture.
4. Implemented recommendations require separate architecture changes where architecture information is modified.

### 6.6 Access Invariants

1. Every user has exactly one predefined role.
2. Only the four predefined roles are supported initially.
3. Authorization is enforced server-side.
4. Frontend presentation does not constitute authorization.

## 7. Cross-Aggregate Consistency Rules

The following rules involve multiple aggregates and must be coordinated through application services.

### 7.1 Component and Relationship Consistency

When creating a relationship:

1. Validate the source component.
2. Validate the target component.
3. Verify both components belong to the same landscape.
4. Validate the relationship type.
5. Create the relationship.
6. Record the architecture change.
7. Advance the architecture version.

The operation must commit consistently.

### 7.2 Component Deletion

Component deletion must preserve architecture integrity.

A component must not be physically deleted while active
architecture relationships reference it.

The application must identify dependent architecture information
before permitting deletion.

The initial implementation uses restrictive deletion semantics.

Relationships and other dependent information must be explicitly
resolved before deletion can proceed.

Successful deletion must participate in architecture change
recording and architecture version advancement.

Historical change records and retained analysis results must
remain intact after deletion.

### 7.3 Ownership Consistency

Ownership assignments must reference valid components and identifiable owners.

Ownership changes must be recorded in change history.

### 7.4 Technology Consistency

Technology associations must reference valid components.

Technology lifecycle information must remain consistent with the associated technology information.

### 7.5 Architecture Version Consistency

Architecture modifications, change-history records and version advancement must participate in one database transaction.

A transaction containing multiple architecture modifications advances the version once.

### 7.6 Analysis Consistency

Analysis executions must identify the architecture version used.

The analysis result must remain associated with its original execution and must not silently change when current architecture information changes.

### 7.7 Recommendation Consistency

Recommendation review decisions must be recorded independently of architecture modifications.

Implementing a recommendation that changes architecture information requires a separate authorized architecture operation.

### 7.8 Import Consistency

The initial import implementation uses all-or-nothing transactional
semantics.

An import must pass validation before architecture modifications
are committed.

The import preview must distinguish:

- New architecture elements.
- Existing elements with proposed updates.
- Duplicate records.
- Invalid records.
- Conflicting records.

Duplicate and conflict detection must use explicitly defined
matching rules.

Existing architecture information must not be silently overwritten.

Invalid or conflicting records prevent the import from being
committed until the conflicts are resolved.

A successful import commits all accepted modifications,
corresponding architecture change records and architecture
version advancement within one transaction.

A failed import must not leave partially committed architecture
modifications.

## 8. Transaction Coordination

The initial implementation uses Spring-managed transactions backed by PostgreSQL.

### 8.1 Architecture Modification Transaction

A successful architecture modification must coordinate:

- Aggregate modification.
- Architecture Change creation.
- Architecture Version advancement.

These operations commit together.

### 8.2 Multi-Modification Transaction

When one business operation modifies multiple architecture aggregates,
the transaction coordinates all relevant modifications.

Examples include:

- Architecture imports.
- Bulk component updates.
- Relationship updates accompanying component changes.

For architecture imports, the initial implementation uses
all-or-nothing transaction semantics.

The import process must:

1. Complete parsing and validation before execution.
2. Present the proposed changes for user review.
3. Require explicit user confirmation.
4. Apply all accepted architecture modifications within one
   database transaction.
5. Record all corresponding architecture changes.
6. Advance the architecture version exactly once.
7. Commit all modifications together.

If execution fails, the complete transaction must roll back.

A failed import must not leave partially committed architecture
modifications, change records or version advancements.

Import preview and cancellation must not modify authoritative
architecture data.

### 8.3 Read Operations

Read operations must not:

- Modify architecture aggregates.
- Create architecture change records.
- Advance architecture versions.

### 8.4 Failed Transactions

A failed transaction must leave no partially committed architecture modifications, corresponding change records or version advancements.

### 8.5 Analysis Transactions

Analysis execution and result retention must preserve their original architecture version and execution parameters.

Analysis operations must not modify architecture data.

## 9. Important Domain Cardinalities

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

Some cardinalities remain subject to clarification, particularly ownership and recommendation review history.

## 10. Temporal Concepts

The domain distinguishes four temporal concepts.

| Concept | Meaning |
|---|---|
| Valid Time | When a relationship or fact is true in the modeled enterprise |
| Transaction Time | When Cognigraph records and commits a fact |
| Analysis Time | When an analysis execution occurs |
| Architecture Version | The logical architecture state associated with a modification or analysis |

These concepts must not be conflated.

### 10.1 Relationship Validity

Relationship validity periods are optional domain metadata.

When validity information is provided, it describes the period
during which the relationship is considered valid in the modeled
enterprise.

The initial implementation does not require mandatory temporal
validity for every relationship.

The initial implementation does not require bitemporal persistence.

Architecture Version identifies the logical architecture state
associated with a committed modification or analysis execution.

Validity metadata must not be interpreted as a complete historical
reconstruction mechanism.

The effect of relationship validity periods on dependency traversal
and impact analysis requires explicit definition before implementation.

## 11. Aggregate Ownership and Module Boundaries

### 11.1 Aggregate Ownership

Each aggregate has exactly one owning module.

The owning module controls the aggregate's lifecycle, state transitions and invariants.

| Owning Module | Owned Aggregates |
|---|---|
| Identity and Access | User |
| Architecture Landscape | Architecture Component |
| Relationships | Architecture Relationship |
| Governance and Lifecycle | Ownership, Technology Association |
| Change History and Provenance | Architecture Version, Architecture Change |
| Dependency and Impact Analysis | Analysis Execution |
| Recommendations | Recommendation |

Modules without aggregate ownership provide application capabilities, orchestration, integration or presentation services.

### 11.2 Modules Without Aggregate Ownership

The following modules do not initially own domain aggregates:

| Module | Responsibility | Interaction with Domain Modules |
|---|---|---|
| Visualization and Search | Search, visualization and read-oriented projections | Retrieves architecture information through public application interfaces |
| Import and Integration | External data ingestion, mapping, validation and import orchestration | Coordinates modifications through the owning modules |
| AI Architecture Assistant | AI-assisted exploration and provider integration | Retrieves architecture information and invokes permitted application capabilities |

These modules must not directly modify aggregates owned by other modules.

Their responsibilities do not require independent aggregate roots under the current domain model.

### 11.3 Module Interaction Rules

The following rules apply:

1. Only the owning module may modify its aggregates.
2. Other modules must use the owning module's public application interfaces.
3. Cross-module repository access is prohibited.
4. Internal domain objects must not be exposed as public module contracts.
5. Cross-module references use stable identifiers.
6. Shared database access does not imply shared aggregate ownership.
7. Transaction coordination must not bypass module boundaries.
8. Read-oriented modules must not become alternative owners of authoritative domain information.
9. Infrastructure adapters must not bypass application interfaces to modify domain aggregates.

### 11.4 Ownership and Transaction Coordination

Aggregate ownership does not prevent application services from coordinating operations involving multiple aggregates.

Cross-aggregate operations must preserve the invariants of every affected aggregate.

The initial implementation uses Spring-managed transactions backed by PostgreSQL.

For architecture modifications, coordination must include the relevant owning modules and Change History and Provenance.

The architecture modification, corresponding change records and architecture version advancement must commit consistently.

### 11.5 Ownership and Module Dependencies

Module dependencies must be explicit and directed.

A module may consume another module's published application capabilities but must not depend on its internal implementation.

Module dependencies must not introduce circular dependencies.

The detailed module dependency rules and permitted interaction matrix belong to the Architectural Blueprint.

## 12. Aggregate Design Constraints

The initial implementation must respect the following constraints:

- No aggregate owns the entire architecture landscape.
- Architecture Components and Relationships remain separate aggregates.
- Analysis Results remain associated with their original Analysis Execution.
- Architecture Changes are immutable after commit.
- Architecture Version is a logical identifier, not a complete historical snapshot.
- Recommendations cannot independently modify architecture data.
- AI functionality cannot become the authoritative owner of architecture facts.
- Cross-aggregate consistency is coordinated by application services.
- PostgreSQL remains the initial system of record.
- No distributed transaction infrastructure is required.
- Full historical state reconstruction is outside Phase 1.
- Historical rollback is outside Phase 1.
- Mandatory bitemporal persistence is outside Phase 1.

## 13. Domain Scope and Limitations

The initial domain design does not require:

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
- Mandatory external AI availability.
- Full enterprise-wide compliance automation.
- Mandatory CMDB integration.
- Mandatory event-driven integration.
- Infrastructure orchestration through Kubernetes.

These capabilities may be considered if future approved requirements justify them.

## 14. Unresolved Domain Design Questions

| Question | Impact | Recommended next step |
|---|---|---|
| Component type-specific attributes | Component aggregate structure | Define common and specialized attributes |
| Component deletion behavior | Component and Relationship consistency | Define cascade, restriction or explicit cleanup rules |
| Relationship duplicate rules | Relationship validation | Define uniqueness semantics |
| Relationship validity periods | Relationship temporal behavior | Clarify optional metadata and validity rules |
| Ownership cardinality | Ownership aggregate | Determine whether multiple owners are permitted |
| Ownership history | Governance and history | Define temporal ownership behavior |
| Technology identity | Technology Association | Decide when a reusable catalogue is justified |
| Team lifecycle | Identity and Governance | Define Team creation, update, retirement and reference-integrity behavior. |
| Architecture Change granularity | Change History | Define whether bulk operations produce individual or grouped records |
| Analysis result retention | Analysis Execution | Establish retention requirements |
| Recommendation evidence | Recommendations | Define supported evidence references |
| Recommendation review history | Recommendations | Clarify whether multiple review decisions must be retained |
| Import identity matching | Import and Integration | Define stable identifier matching and fallback rules |
| Import conflict resolution | Import and Integration | Define behavior for conflicting existing records |
| Import validation failures | Import and Integration | Confirm whether validation failures block the entire import |

Unresolved questions must not be silently converted into implementation assumptions.

## 15. Relationship to Subsequent Design

This aggregate design provides the foundation for:

1. Module ownership and responsibility definitions.
2. Public application interface contracts.
3. Permitted module dependencies and interaction rules.
4. Cross-module transaction coordination.
5. Persistence design.
6. Architecture Blueprint updates.
7. Detailed implementation design.

The aggregate design establishes domain ownership and consistency boundaries.

The Architectural Blueprint defines the overall module architecture, module dependencies and architectural interaction constraints.

Neither document prescribes implementation-specific classes, database tables, REST endpoints or repository structures.

## 16. Requirements and Architecture Traceability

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

## 17. Governing Documents

This document is subordinate to:

- Approved Product Vision and Problem Statement.
- Approved Functional Requirements.
- Approved Non-Functional Requirements.
- Approved Use Cases.
- Architecture Principles.
- ADR-001 through ADR-007.
- Cognigraph Domain Glossary.
- Cognigraph Conceptual Domain Model.
- Cognigraph Domain Context.

No new functional requirements or accepted architecture decisions are introduced by this document.