# Cognigraph Architecture Blueprint Consistency Review

**Version:** 1.0
**Status:** Review Report
**Project:** Cognigraph

## 1. Executive Summary

The Architecture Blueprint v0.1 is broadly consistent with ADR-001 through
ADR-007, the approved requirements, domain documentation and Aggregate
Design v0.3.

The accepted architectural decisions are preserved:

- A single modular monolith.
- PostgreSQL as the sole initial system of record.
- Backend-controlled and optional AI integration.
- Single-tenant self-hosted deployment.
- Java 25/Spring and React/TypeScript.
- Four-role RBAC.
- Sequential architecture versioning and retained analysis metadata/results.

No Critical finding demonstrates an actual contradiction with an accepted
ADR or approved requirement. Major findings concern missing finalization
of operational and traceability detail. In particular, the blueprint should
not yet be approved as an implementation baseline until module interface
contracts, transaction coordination, backup/recovery responsibility,
benchmark parameters and individual requirement mappings are more explicit.

**Overall readiness:** Not ready for unconditional approval. Ready to
progress to detailed design if the Major findings are resolved or explicitly
accepted as deferred design questions.

## 2. Scope and Reviewed Documents

The review inspected:

- Architecture Blueprint:
  `docs/02-architecture/architecture-blueprint.md`
- Architecture Principles:
  `docs/02-architecture/architecture-principles.md`
- ADR-001 through ADR-007:
  `docs/02-architecture/decisions/`
- Architecture diagrams:
  `docs/02-architecture/diagrams/system-context.md`
  `docs/02-architecture/diagrams/container-architecture.md`
  `docs/02-architecture/diagrams/module-architecture.md`
  `docs/02-architecture/diagrams/deployment-architecture.md`
- Domain documentation:
  `docs/04-domain/domain-glossary.md`
  `docs/04-domain/domain-model.md`
  `docs/04-domain/domain-context.md`
  `docs/04-domain/aggregate-design.md`
  `docs/04-domain/README.md`
- Product and requirements:
  `docs/01-product/product-vision.md`
  `docs/01-product/problem-statement.md`
  `docs/03-requirements/functional-requirements.md`
  `docs/03-requirements/non-functional-requirements.md`
  `docs/03-requirements/use-cases.md`
  `docs/03-requirements/requirements-traceability.md`

No source document was modified.

## 3. Findings by Severity

### 3.1 Critical

No Critical findings were identified.

The accepted ADR-001 through ADR-007 decisions and the Blueprint do not
contain an actual mutually exclusive contradiction.

### 3.2 Major

#### BCR-M01: Public module interface contracts are unresolved

**Affected documents and sections:**

- Architecture Blueprint: Section 6.1, Section 6.2 and Section 6.3.
- Aggregate Design: Section 11.1 through Section 11.5.
- ADR-001: Section 4.

**Evidence:**

The Blueprint and Aggregate Design correctly prohibit direct modification
of aggregates owned by another module and prohibit cross-module repository
access. However, the Blueprint does not specify the public application
interfaces or coordination contracts that enforce these rules.

**Classification:** Major unresolved design question.

**Why it matters:** It is possible for implementation to create well-named
modules that still bypass ownership through shared repositories or
persistence models.

**Recommended corrective action:** Define module public application
interfaces, permitted read and write operations, stable identifiers and
cross-module transaction entry points before implementation.

#### BCR-M02: NFR-002 performance realization lacks a benchmark definition

**Affected documents and sections:**

- NFR-002: Section 3, Performance.
- NFR-004: Section 4, Scalability.
- Architecture Blueprint: Section 15 and Section 16.1.
- ADR-002: Section 4 and Section 5.

**Evidence:**

The Blueprint assigns traversal to the Dependency and Impact Analysis
module and PostgreSQL, and ADR-002 permits recursive relational queries.
It does not define the agreed reference dataset or traversal depth required
by NFR-002.

**Classification:** Major traceability gap.

**Why it matters:** The 2-second analysis target, 1,000 components and
5,000 relationships cannot be verified without an agreed dataset and query
profile.

**Recommended corrective action:** Establish representative data volumes,
relationship distributions, depth limits and benchmark cases.

#### BCR-M03: Backup and recovery responsibilities are incomplete

**Affected documents and sections:**

- NFR-016: Section 6, Backup and Recovery.
- Architecture Blueprint: Section 11.3 and Section 16.1.
- Deployment diagram:
  `docs/02-architecture/diagrams/deployment-architecture.md`.
- ADR-004: Section 4.
- ADR-005: Containerization and Deployment section.

**Evidence:**

The Blueprint requires the deployment owner to establish logical or physical
backups, restoration, exercises and configuration backup, but it does not
document an assigned owner or an executable procedure.

**Classification:** Major unresolved operational requirement.

**Why it matters:** NFR-016 requires deployment documentation and tested
recovery procedures. The deployment topology alone does not realize the
requirement.

**Recommended corrective action:** Add the responsible role, backup
procedure, restore procedure and restoration-test cadence. RTO/RPO may
remain open project decisions, but ownership and verification responsibility
must not remain implicit.

#### BCR-M04: Individual requirements traceability remains incomplete

**Affected documents and sections:**

- Requirements Traceability: Section 3 and Section 4.
- Architecture Blueprint: Section 16.
- Aggregate Design: Section 16.

**Evidence:**

The requirements traceability artifact uses range placeholders:
FR-001–FR-048 and NFR-001–NFR-039. The Blueprint provides category-level
mappings, not individual mappings to modules, interfaces, data structures,
quality mechanisms and deployment elements.

**Classification:** Major traceability gap.

**Why it matters:** Category-level mappings support review but do not
demonstrate complete coverage or identify unmapped requirements.

**Recommended corrective action:** Establish explicit or justified
system-wide mappings for individual FR, NFR and UC identifiers before final
blueprint approval.

#### BCR-M05: Import atomicity and conflict semantics are not fully defined

**Affected documents and sections:**

- FR-029: Import Validation.
- FR-030: Import Error Reporting.
- FR-031: Import Preview.
- UC-013: Exception and Domain Rules.
- Architecture Blueprint: Section 6.8 and Section 10.2.
- Aggregate Design: Section 8.2 and Section 14.

**Evidence:**

The Blueprint proposes an all-or-nothing import transaction. The Aggregate
Design also recommends all-or-nothing but identifies import atomicity and
conflict resolution as unresolved. FR-028 to FR-032 and UC-013 establish
validation and preview, but do not define duplicate/conflict identity rules.

**Classification:** Major unresolved design question.

**Why it matters:** Transaction behavior and update-versus-create semantics
must be consistent across the import module and owning aggregates.

**Recommended corrective action:** Define duplicate identity, conflict
resolution, preview commitment behavior and whether import atomicity is
mandatory before implementation.

#### BCR-M06: Relationship temporal validity semantics are unresolved

**Affected documents and sections:**

- FR-008: Relationship Metadata.
- Functional Requirements open questions: relationship validity and temporal
  changes.
- Architecture Blueprint: Section 8.3.
- Aggregate Design: Section 10 and Section 14.
- Domain Model: Validity Periods.

**Evidence:**

The documents consistently distinguish Architecture Version, Valid Time,
Transaction Time and Analysis Time. They do not define whether relationship
validity periods are mandatory, optional metadata or enforceable temporal
semantics.

**Classification:** Major unresolved domain question.

**Why it matters:** Validity periods influence traversal, impact analysis
and duplicate detection, but mandatory bitemporal persistence is not required.

**Recommended corrective action:** Clarify relationship validity behavior
or explicitly defer it. Do not implement mandatory bitemporal persistence
before approved requirements justify it.

### 3.3 Minor

#### BCR-MIN01: Module diagram omits the full change-history coordination

**Affected documents and sections:**

- Architecture Blueprint: Section 6.4 and Section 6.7.
- Module diagram:
  `docs/02-architecture/diagrams/module-architecture.md`.
- Aggregate Design: Section 11.4.

**Evidence:**

The text requires architecture modification, change-history recording and
version advancement to participate in one transaction. The module diagram
shows the relevant ownership but not explicit coordination edges from
Architecture Landscape, Relationships or Governance and Lifecycle to
Change History and Provenance.

**Classification:** Minor diagram incompleteness.

**Why it matters:** The transaction is understandable in text but may be
missed in an architectural view.

**Recommended corrective action:** Update the module diagram when diagram
detail is revised to show transaction coordination, while preserving the
fact that repositories remain module-owned.

#### BCR-MIN02: Authentication infrastructure scope is ambiguous

**Affected documents and sections:**

- ADR-005: Security and Authentication.
- ADR-006: Context and Decision.
- Architecture Blueprint: Section 9.1 and Section 9.3.
- Domain Context: Section 6.1 and Section 13.

**Evidence:**

ADR-005 establishes application-managed authentication for the initial
implementation and allows future external identity-provider integration.
The Blueprint and Domain Context mention authentication infrastructure as
external but also preserve Cognigraph's role resolution and authorization
responsibility.

**Classification:** Minor ambiguity, not an accepted-decision contradiction.

**Why it matters:** The external/internal distinction could be interpreted
as current external identity-provider support.

**Recommended corrective action:** State explicitly in the Blueprint and
Domain Context that external identity-provider integration is deferred and
the initial implementation uses application-managed authentication.

#### BCR-MIN03: AI conversation-context storage is not fixed

**Affected documents and sections:**

- UC-010: Conversation Context.
- Architecture Blueprint: Section 10.3 and Section 11.1.
- NFR-005: Section 4, Horizontal Scalability.
- ADR-003: Optional AI and backend-controlled integration.

**Evidence:**

The Blueprint allows conversation context to be stored in PostgreSQL or
provided explicitly by the request. It does not mandate an implementation.

**Classification:** Minor open implementation detail.

**Why it matters:** Server-local conversation state would break the
stateless-instance assumption for follow-up questions.

**Recommended corrective action:** Select PostgreSQL persistence or
request-explicit context during implementation design. Do not add Redis or
other infrastructure solely for this requirement.

#### BCR-MIN04: Recommendation review history has inconsistent cardinality

**Affected documents and sections:**

- Aggregate Design: Section 4.8 and Section 9.
- Domain Model: Recommendation and Review Decision relationships.
- UC-011: Main Success Scenario and postconditions.

**Evidence:**

The Aggregate Design permits multiple review decisions in its cardinality
table. The Conceptual Domain Model indicates a recommendation to a review
decision relationship with less explicit history semantics.

**Classification:** Minor domain-model ambiguity.

**Why it matters:** The first accepted/rejected/deferred lifecycle should
be clear whether one current review decision or a complete decision history
is retained.

**Recommended corrective action:** Clarify whether Review Decision is a
current status or an immutable history, or explicitly retain both concepts.

#### BCR-MIN05: Component deletion behavior remains unresolved

**Affected documents and sections:**

- FR-003: Architecture Component Details.
- UC-012: Deleted architecture element behavior.
- Aggregate Design: Section 7.2 and Section 14.
- Architecture Blueprint: Section 15.

**Evidence:**

The Blueprint prohibits partial invalid relationship references but defers
the deletion policy. The Aggregate Design leaves cascade, restriction or
cleanup behavior open.

**Classification:** Minor domain question.

**Why it matters:** Deletion interacts with relationships, change history,
ownership and version advancement.

**Recommended corrective action:** Adopt and document one explicit deletion
policy before implementation.

### 3.4 Informational

#### BCR-I01: Kubernetes and HA are appropriately deferred

**Affected documents and sections:**

- ADR-004: Section 4.
- ADR-005: Containerization and Deployment.
- Architecture Blueprint: Section 11 and Section 15.

**Evidence:** The Blueprint retains Docker Compose, self-hosted deployment,
PostgreSQL and whole-backend scaling. It introduces no Kubernetes or HA
dependency.

**Classification:** Informational consistency confirmation.

#### BCR-I02: The technology stack is consistently applied

**Affected documents and sections:**

- ADR-005: Section 4.
- Architecture Blueprint: Section 3, Section 5 and Section 14.
- Container and deployment diagrams.

**Evidence:** Java 25/Spring, React/TypeScript, PostgreSQL, Docker Compose,
REST/OpenAPI and GitHub Actions remain consistent across the architecture
and diagrams.

**Classification:** Informational consistency confirmation.

#### BCR-I03: AI remains advisory and read-only

**Affected documents and sections:**

- ADR-003: Section 4.
- FR-033–FR-037.
- UC-010 and UC-011.
- Architecture Blueprint: Section 10.3.
- Aggregate Design: Analysis and Recommendation invariants.

**Evidence:** The Blueprint separates deterministic retrieval and analysis
from provider-generated interpretation and prohibits AI modification.

**Classification:** Informational consistency confirmation.

## 4. Cross-Document Consistency Assessment

### 4.1 ADR-001

Consistent. The Blueprint and Aggregate Design preserve one backend deployable
and explicit module boundaries.

### 4.2 ADR-002

Consistent. PostgreSQL remains the system of record. No graph database or
cross-database synchronization is introduced as an initial dependency.

### 4.3 ADR-003

Consistent. AI remains optional, backend-controlled, provider-isolated and
read-only. No vector database or dedicated AI infrastructure is mandated.

### 4.4 ADR-004

Consistent. One organizational landscape is preserved and no tenant concepts
are introduced.

### 4.5 ADR-005

Consistent. The Blueprint and diagrams use the accepted technology stack.
No additional mandatory infrastructure is introduced.

### 4.6 ADR-006

Consistent. The four roles and one-role-per-user constraints are reflected
in the Blueprint and User aggregate.

One open point is the exact external identity-provider scope, which is
clarified in BCR-MIN02.

### 4.7 ADR-007

Consistent. Sequential versions, transactional advancement and retained
analysis executions/results are aligned.

No complete snapshot or exact historical reconstruction is presented as
accepted.

## 5. Requirements Traceability Gaps

The following requirements lack complete individual realization or final
architectural detail:

| Requirement | Gap |
|---|---|
| FR-022 | ADR-007 defines retained metadata/results, but exact retention and historical rerun limits remain to be detailed |
| FR-031 | Import preview behavior is represented; duplicate/conflict semantics remain open |
| FR-045 | Business Capability is mapped as an Architecture Component type, but public capability-management operations remain detailed-design work |
| FR-046–FR-048 | Recommendation persistence and review lifecycle are mapped; evidence granularity and review history are unresolved |
| NFR-002 | Reference dataset and traversal benchmark are missing |
| NFR-005 | Stateless-instance assumptions require implementation verification |
| NFR-016 | Backup, restore and tested recovery procedures are incomplete |
| NFR-024–NFR-026 | Logging and metrics are identified; implementation evidence is pending |
| NFR-030–NFR-032 | REST, OpenAPI, CSV/JSON and provider boundaries are selected; conventions remain incomplete |
| NFR-039 | AI data transmission policy and configuration are unresolved |

## 6. Open Architectural Questions

1. What public application interfaces enforce module and aggregate boundaries?
2. What is the representative traversal benchmark for NFR-002?
3. Who is responsible for PostgreSQL backup and restoration, and how is
   recovery verified?
4. What duplicate, conflict and preview behavior applies to imports?
5. Are relationship validity periods metadata or enforceable temporal facts?
6. What ownership cardinality and ownership history model are required?
7. When is a reusable technology catalogue justified?
8. Is Review Decision a current lifecycle state or immutable history?
9. What component-deletion policy applies to relationships and change history?
10. How is AI follow-up context persisted or supplied across backend instances?

## 7. Recommended Corrective Actions

1. Define public module application interfaces and allowed aggregate operations.
2. Establish a representative graph benchmark and traversal limits.
3. Document PostgreSQL backup, restore, responsibility and test cadence.
4. Complete individual FR, UC and NFR-to-module/interface/data mappings.
5. Clarify import all-or-nothing behavior and conflict resolution.
6. Define relationship-valid-time semantics or explicitly defer them.
7. Clarify external versus application-managed authentication for the initial
   environment.
8. Decide and document AI conversation-context storage.
9. Clarify recommendation review history cardinality.
10. Define component-deletion and relationship-cleanup behavior.

## 8. Overall Assessment and Readiness Recommendation

**Overall recommendation:** Do not approve the Blueprint as an
implementation baseline until the Major findings are resolved or formally
recorded as deferred design questions.

The Blueprint is structurally consistent with the approved architecture and
domain design. ADR-001 through ADR-007 do not require rewriting. The
remaining work is strengthening explicit module contracts, transaction
coordination, operational evidence and requirements traceability.
