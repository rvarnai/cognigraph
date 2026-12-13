# Cognigraph Module Design

**Version:** 0.1
**Status:** Proposed
**Project:** Cognigraph

## 1. Purpose

This document defines the logical module boundaries and interaction
contracts of Cognigraph's modular monolith.

It establishes:

- Module responsibilities.
- Aggregate ownership.
- Public application interfaces.
- Permitted module dependencies.
- Cross-module interaction rules.
- Transaction coordination.
- Read and write responsibilities.

This document does not prescribe concrete Java packages,
classes, REST endpoints or database tables.

## 2. Governing Architecture

The module design derives from:

- Architecture Blueprint.
- Architecture Principles.
- ADR-001 through ADR-007.
- Cognigraph Aggregate Design.
- Approved Functional Requirements.
- Approved Use Cases.

The modular monolith remains one backend deployable.

Modules are logical boundaries within the same application process.

## 3. Module Design Principles

1. Every aggregate has exactly one owning module.
2. Only the owning module may modify its aggregates.
3. Modules interact through explicitly defined public application interfaces.
4. Cross-module repository access is prohibited.
5. Internal domain objects must not be exposed as public contracts.
6. Cross-module references use stable identifiers.
7. Transaction coordination must preserve module ownership.
8. Shared PostgreSQL access does not imply shared aggregate ownership.
9. Module dependencies must remain explicit and testable.

## 4. Module Responsibilities and Ownership

| Module | Owned aggregates | Principal responsibility |
|---|---|---|
| Identity and Access | User | Authentication and authorization |
| Architecture Landscape | Architecture Component | Component and landscape management |
| Relationships | Architecture Relationship | Relationship management and validation |
| Governance and Lifecycle | Ownership, Technology Association | Ownership and technology governance |
| Change History and Provenance | Architecture Version, Architecture Change | Versioning and change recording |
| Dependency and Impact Analysis | Analysis Execution | Deterministic dependency and impact analysis |
| Recommendations | Recommendation | Recommendation lifecycle and review |
| Visualization and Search | None | Search and presentation-oriented projections |
| Import and Integration | None | External data parsing, mapping and import coordination |
| AI Architecture Assistant | None | AI-assisted exploration and interpretation |

The aggregate ownership assignments are governed by the
Cognigraph Aggregate Design document.

## 5. Public Module Interfaces

Each module exposes application-level interfaces for operations
that other modules are permitted to request.

Public contracts must use stable identifiers and explicit request
and response models.

Internal repositories, aggregate implementations and persistence
models must not be exposed.

### 5.1 Identity and Access

Responsibilities:

- Establish authenticated user identity.
- Resolve the assigned role.
- Evaluate authorization permissions.

### 5.2 Architecture Landscape

Responsibilities:

- Create and modify architecture components.
- Retrieve component information.
- Validate component identity and classification.
- Coordinate component deletion.

### 5.3 Relationships

Responsibilities:

- Create and modify relationships.
- Validate relationship types.
- Validate source and target component references.
- Retrieve relationship information.

### 5.4 Governance and Lifecycle

Responsibilities:

- Manage ownership assignments.
- Manage technology associations.
- Validate governance information.

### 5.5 Change History and Provenance

Responsibilities:

- Coordinate architecture version advancement.
- Record architecture modifications.
- Provide change-history information.
- Associate changes with architecture versions.

### 5.6 Dependency and Impact Analysis

Responsibilities:

- Execute deterministic dependency analysis.
- Execute impact analysis.
- Retrieve architecture information through permitted interfaces.
- Retain analysis metadata and results.

### 5.7 Recommendations

Responsibilities:

- Create recommendations.
- Maintain recommendation review status.
- Record review decisions.
- Retrieve recommendation information.

### 5.8 Visualization and Search

Responsibilities:

- Provide search operations.
- Assemble UI-oriented architecture projections.
- Retrieve information through owning module interfaces.

### 5.9 Import and Integration

Responsibilities:

- Parse external architecture data.
- Map external records.
- Validate proposed changes.
- Generate import previews.
- Coordinate authorized architecture modifications.

### 5.10 AI Architecture Assistant

Responsibilities:

- Retrieve architecture-grounded context.
- Invoke deterministic analysis services.
- Coordinate optional AI provider requests.
- Return advisory answers and interpretations.

The AI module cannot modify authoritative architecture aggregates.

## 6. Module Dependency Rules

The following dependencies are permitted in principle:

| Consumer | Provider | Purpose |
|---|---|---|
| Visualization and Search | Architecture Landscape | Component projections |
| Visualization and Search | Relationships | Relationship projections |
| Import and Integration | Architecture Landscape | Component modifications |
| Import and Integration | Relationships | Relationship modifications |
| Dependency and Impact Analysis | Architecture Landscape | Component information |
| Dependency and Impact Analysis | Relationships | Dependency traversal |
| Recommendations | Governance and Lifecycle | Governance context |
| Recommendations | Dependency and Impact Analysis | Analysis evidence |
| AI Architecture Assistant | Architecture Landscape | Architecture retrieval |
| AI Architecture Assistant | Relationships | Relationship retrieval |
| AI Architecture Assistant | Dependency and Impact Analysis | Deterministic analysis |
| AI Architecture Assistant | Governance and Lifecycle | Governance context |

These dependencies do not grant ownership of another module's
aggregates.

## 7. Cross-Module Transaction Coordination

Architecture modifications must coordinate:

- Modification by the owning module.
- Architecture Change recording.
- Architecture Version advancement.

The initial implementation uses Spring-managed transactions
backed by PostgreSQL.

The transaction boundary must preserve aggregate ownership.

Cross-module operations must invoke public application interfaces
rather than directly modifying another module's repositories.

Multiple modifications within one business transaction advance
the architecture version once.

Failed transactions must not leave partial modifications,
change records or version advancements.

## 8. Import Coordination

Import operations coordinate modifications through the public
interfaces of the owning modules.

The Import and Integration module does not own imported
Architecture Components or Architecture Relationships.

A successful import must preserve transactional consistency
across all affected modules.

## 9. Architecture and Dependency Tests

Automated tests should verify:

- Aggregate ownership boundaries.
- Prohibited cross-module repository access.
- Permitted module dependencies.
- Public interface usage.
- Absence of dependency cycles.
- Transactional consistency.
- Authorization enforcement.

## 10. Open Design Questions

- Exact public interface signatures.
- Concrete request and response models.
- Read projection strategy.
- Cross-module transaction orchestration details.
- Import conflict resolution.
- Module package structure.

These questions must be resolved during implementation design.

## 11. Governing Documents

- Architecture Blueprint.
- Architecture Principles.
- ADR-001 through ADR-007.
- Cognigraph Aggregate Design.
- Approved Functional Requirements.
- Approved Use Cases.