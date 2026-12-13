# Cognigraph Domain Glossary

**Version:** 1.0
**Status:** Proposed
**Project:** Cognigraph

## 1. Purpose

This glossary establishes the shared business and domain language used throughout Cognigraph.

It provides the terminology foundation for domain modeling, architecture design, requirements interpretation and implementation.

The glossary is:
- Independent of programming languages and frameworks.
- Independent of database and persistence technology.
- Independent of REST API and user-interface design.
- Traceable to approved requirements and accepted architecture decisions.

### 1.1 Classification

Each term is classified as follows:

- **Confirmed:** Directly established by approved requirements or accepted ADRs.
- **Derived:** A necessary or coherent interpretation of confirmed concepts.
- **Proposed:** A conceptual addition requiring domain review.
- **Unresolved:** An ambiguity requiring clarification.

## 2. Core Architecture Domain

### Architecture Landscape

**Definition:** The single enterprise architecture landscape managed by one Cognigraph deployment.

**Classification:** Derived.

**Relevant requirements:** FR-001–FR-009, NFR-038, ADR-004.

**Related concepts:** Architecture Component, Architecture Relationship, Architecture Version.

**Domain rules:**
- A deployment manages one organizational landscape.
- The landscape is the logical scope of architecture information.
- Multi-tenancy is outside the initial scope.

**Open questions:**
- Whether the landscape should eventually become an explicit domain entity.
- Whether multiple environments belong to one landscape or represent separate landscapes.

### Architecture Component

**Definition:** An identifiable element of an enterprise architecture represented in the landscape.

**Classification:** Confirmed.

**Relevant requirements:** FR-001–FR-005, FR-021–FR-027.

**Related concepts:** Component Type, Architecture Relationship, Ownership, Lifecycle.

**Domain rules:**
- Every component has an identity.
- Every component has a component type.
- Components can participate in architecture relationships.
- Components may have ownership, lifecycle and technology information.
- Components are subjects of dependency and impact analysis.

**Open questions:**
- Type-specific attributes.
- Component identity and uniqueness rules.
- Whether component types are extensible.

### Component Type

**Definition:** A classification describing the architectural nature of a component.

**Classification:** Confirmed.

**Relevant requirements:** FR-002.

**Examples:**
- Business Application.
- Business Capability.
- Service.
- Database.
- Interface.
- Infrastructure Resource.

**Domain rules:**
- A component has one defined component type in the initial model.
- Type-specific behavior and attributes must be defined through domain modeling.

### Architecture Relationship

**Definition:** A semantically meaningful connection between two architecture components.

**Classification:** Confirmed.

**Relevant requirements:** FR-006–FR-009.

**Related concepts:** Relationship Type, Relationship Metadata, Valid Time.

**Domain rules:**
- A relationship connects identifiable components.
- A relationship has a defined semantic type.
- Relationship validation prevents invalid references.
- Relationship direction and meaning must be respected during traversal.
- Relationships may carry metadata.
- Relationship validity must not be confused with architecture version history.

**Open questions:**
- Duplicate relationship rules.
- Whether relationships can be bidirectional.
- Whether validity periods are mandatory or optional.

### Relationship Type

**Definition:** A classification defining the meaning and behavior of an architecture relationship.

**Classification:** Confirmed.

**Relevant requirements:** FR-006, FR-009, UC-004, UC-005.

**Examples:**
- Depends On.
- Uses.
- Calls.
- Accesses.
- Runs On.
- Implements.
- Supports.

**Domain rules:**
- Relationship types have defined semantics.
- Dependency traversal uses only relationship types identified as dependency-relevant.
- Relationship types excluded from dependency traversal must not automatically contribute to impact results.

## 3. Governance and Organizational Domain

### Business Capability

**Definition:** An organizational ability that contributes to achieving a business outcome.

**Classification:** Confirmed.

**Relevant requirements:** FR-002, FR-021, FR-045.

**Related concepts:** Architecture Component, Business Application, Ownership.

### Business Application

**Definition:** An enterprise application represented as an architecture component.

**Classification:** Confirmed.

**Relevant requirements:** FR-001–FR-003, FR-023.

**Related concepts:** Architecture Component, Business Capability, Lifecycle.

### Team

**Definition:** An organizational group that can be responsible for architecture components.

**Classification:** Confirmed.

**Relevant requirements:** FR-026, UC-007.

**Related concepts:** Ownership, Architecture Component.

### Ownership

**Definition:** The responsibility relationship between an organizational owner or team and an architecture component.

**Classification:** Confirmed.

**Relevant requirements:** FR-026, UC-007.

**Domain rules:**
- Ownership identifies responsibility for architecture information or components.
- Ownership information may contribute to impact analysis context.

**Open questions:**
- Whether multiple simultaneous owners are supported.
- Whether ownership changes require historical validity.
- Whether ownership is represented as a relationship or an association.

### Governance

**Definition:** Information used to assess architecture standards, ownership, lifecycle, compliance and organizational policies.

**Classification:** Derived.

**Relevant requirements:** FR-023–FR-027.

**Domain rules:**
- Governance information provides context for architecture decisions.
- Governance data does not imply automated compliance enforcement.
- Governance findings may support recommendations.

### Lifecycle

**Definition:** The management state of an architecture component or technology.

**Classification:** Confirmed.

**Relevant requirements:** FR-023–FR-025.

**Related concepts:** Architecture Component, Technology, Technology Lifecycle.

**Open questions:**
- Complete lifecycle state definitions.
- Whether lifecycle transitions require validation.
- Whether lifecycle state changes must preserve previous values.

### Technology

**Definition:** A technology used by or associated with an architecture component.

**Classification:** Confirmed.

**Relevant requirements:** FR-024, FR-025, UC-009.

**Related concepts:** Technology Association, Technology Lifecycle.

**Open questions:**
- Whether technologies are reusable catalogue entries.
- Whether technology identity is global or component-specific.

### Technology Association

**Definition:** An association between an architecture component and a technology.

**Classification:** Derived.

**Relevant requirements:** FR-024, FR-025.

**Domain rules:**
- A component may be associated with technologies.
- Technology associations can provide context for lifecycle assessments.

## 4. Architecture History and Versioning

### Architecture Version

**Definition:** A monotonically increasing logical identifier representing a successfully committed architecture state.

**Classification:** Confirmed under ADR-007.

**Relevant requirements:** FR-022, FR-042, ADR-007.

**Domain rules:**
- Architecture versions advance following successful architecture modifications.
- Failed transactions do not advance the version.
- Read operations do not advance the version.
- Analysis executions reference the architecture version against which they were performed.

**Important distinction:**

An architecture version identifies a logical state. It does not guarantee that the complete historical state can be reconstructed.

### Architecture Change

**Definition:** A recorded modification to architecture or associated governance information.

**Classification:** Confirmed.

**Relevant requirements:** FR-042, FR-044, ADR-007.

**Related concepts:** Architecture Version, Change History, Provenance.

### Change History

**Definition:** The ordered collection of recorded architecture changes.

**Classification:** Confirmed.

**Relevant requirements:** FR-042, FR-044, UC-012.

**Domain rules:**
- Changes provide an explanation of how architecture information evolved.
- Change history identifies the responsible user.
- Change history is distinct from architecture approval.
- Complete rollback and historical reconstruction are outside the initial scope.

### Provenance

**Definition:** Information describing the origin or source of architecture information.

**Classification:** Confirmed.

**Relevant requirements:** FR-043, UC-013.

**Examples:**
- Manually maintained information.
- Imported information.
- Information originating from an external source.

**Open questions:**
- Source identity.
- Source-system references.
- Provenance update rules.

## 5. Analysis Domain

### Dependency Analysis

**Definition:** An examination of dependency relationships between architecture components.

**Classification:** Confirmed.

**Relevant requirements:** FR-015–FR-020, UC-004.

**Related concepts:** Architecture Component, Architecture Relationship, Dependency Path.

### Impact Analysis

**Definition:** An assessment of architecture elements potentially affected by a component change or unavailability.

**Classification:** Confirmed.

**Relevant requirements:** FR-015–FR-022, UC-005.

**Domain rules:**
- Impact analysis uses defined relationship semantics.
- Results identify affected architecture elements.
- Results provide explainable dependency paths.
- Analysis output does not automatically establish actual business consequences.

### Analysis Execution

**Definition:** A recorded invocation of a dependency or impact analysis.

**Classification:** Derived from ADR-007.

**Relevant requirements:** FR-022, UC-004, UC-005.

**Domain attributes:**
- Initiating user.
- Execution timestamp.
- Architecture version.
- Analysis type.
- Material analysis parameters.

### Analysis Result

**Definition:** The retained output of an analysis execution.

**Classification:** Derived from ADR-007.

**Relevant requirements:** FR-017–FR-022.

**Domain attributes:**
- Affected elements.
- Relationship paths.
- Analysis context.
- Execution reference.

**Domain rules:**
- Results remain distinguishable from the current architecture state.
- Retained results explain the original analysis.
- Exact historical rerun capability is not guaranteed.

### Dependency Path

**Definition:** An ordered sequence of architecture relationships connecting architecture components.

**Classification:** Derived.

**Relevant requirements:** FR-015–FR-020, UC-004, UC-005.

**Domain rules:**
- Every path consists of connected components and relationships.
- Path direction follows relationship semantics.
- Cycle handling and maximum traversal depth are defined by analysis policy.

## 6. Recommendation Domain

### Recommendation

**Definition:** An advisory proposal for improving architecture quality, reducing risk or addressing an identified architecture concern.

**Classification:** Confirmed.

**Relevant requirements:** FR-046–FR-048, UC-011.

**Domain rules:**
- Recommendations are advisory.
- Recommendations require human review.
- Recommendations do not automatically modify architecture information.

### Supporting Evidence

**Definition:** Architecture facts, analysis results or other information supporting a recommendation.

**Classification:** Derived.

**Relevant requirements:** FR-046–FR-048.

### Review Decision

**Definition:** A recorded human decision concerning a recommendation.

**Classification:** Derived.

**Possible values:**
- Accepted.
- Rejected.
- Deferred.
- Implemented.

**Open questions:**
- Whether all review states are required in Phase 1.
- Whether decisions require comments or justification.
- Whether review decisions require separate authorization.

## 7. Identity and Authorization Domain

### User

**Definition:** An authenticated person interacting with Cognigraph.

**Classification:** Confirmed.

**Relevant requirements:** FR-038–FR-041, ADR-006.

**Domain rules:**
- A user has exactly one assigned role.
- User identity is used for attribution of changes and analysis executions.

### Role

**Definition:** A predefined authorization classification assigned to a user.

**Classification:** Confirmed under ADR-006.

**Values:**
- Administrator.
- Enterprise Architect.
- Architect.
- Viewer.

**Domain rules:**
- Each user has exactly one role.
- Custom roles are outside the initial scope.
- Multiple roles per user are outside the initial scope.

### Permission

**Definition:** An allowed operation associated with a role.

**Classification:** Derived from ADR-006.

**Relevant requirements:** FR-039–FR-041.

**Domain rules:**
- Permissions are enforced by the backend.
- Frontend visibility is not an authorization mechanism.

## 8. Temporal Concepts

### Valid Time

**Definition:** The period during which a relationship or domain fact is considered true in the modeled enterprise.

**Classification:** Derived.

### Transaction Time

**Definition:** The time at which Cognigraph records and commits a domain change.

**Classification:** Derived.

### Analysis Time

**Definition:** The time at which an analysis execution takes place.

**Classification:** Derived.

**Important distinction:**

Valid time, transaction time, analysis time and architecture version represent different concepts. They must not be treated as interchangeable.

Full bitemporal persistence is not required by the initial architecture baseline.

## 9. Integration Concepts

### Import

**Definition:** The controlled process of bringing externally represented architecture information into Cognigraph.

**Classification:** Confirmed.

**Relevant requirements:** FR-028–FR-032, UC-013.

**Domain rules:**
- External records are parsed and validated.
- Imported records are mapped to internal domain concepts.
- Import does not bypass domain validation.
- Successful modifications are recorded through the normal architecture change process.

### Import Preview

**Definition:** A presentation of proposed import changes before they are committed.

**Classification:** Derived.

**Relevant requirements:** FR-028–FR-032, UC-013.

### External Source

**Definition:** An origin outside Cognigraph from which architecture information may be obtained.

**Classification:** Derived.

**Open questions:**
- Source identity.
- Source references.
- Duplicate detection and conflict resolution.

## 10. AI Concepts

### AI Architecture Assistant

**Definition:** An optional capability that uses an external AI provider to interpret architecture information and assist users.

**Classification:** Confirmed under ADR-003.

**Domain rules:**
- AI is optional.
- Architecture retrieval and deterministic analysis remain backend responsibilities.
- AI output is advisory.
- AI does not directly modify authoritative architecture information.
- AI output must remain distinguishable from deterministic architecture facts.

### AI Explanation

**Definition:** A natural-language interpretation of architecture facts or analysis results generated with AI assistance.

**Classification:** Derived.

**Domain rules:**
- Explanations must be grounded in retrieved architecture information.
- AI-generated interpretations are not authoritative domain facts.

## 11. Cross-Cutting Domain Distinctions

The following distinctions are mandatory throughout domain modeling:

| Concept A | Concept B | Distinction |
|---|---|---|
| Architecture Component | Software Module | Domain element versus implementation structure |
| Architecture Version | Transaction Time | Logical state identifier versus commit timestamp |
| Architecture Version | Valid Time | Logical state identifier versus enterprise-time validity |
| Analysis Execution | Analysis Result | Invocation context versus retained output |
| Recommendation | Architecture Change | Advisory proposal versus committed modification |
| Provenance | Change History | Data origin versus recorded modification |
| AI Explanation | Architecture Fact | Interpretation versus authoritative information |
| Dependency Path | Architecture Relationship | Ordered traversal result versus individual domain connection |

## 12. Outstanding Domain Questions

The following topics require further domain review before detailed implementation:

1. Component identity and uniqueness rules.
2. Component-type-specific attributes.
3. Relationship direction, duplication and validation semantics.
4. Relationship validity-period rules.
5. Ownership cardinality and history.
6. Technology catalogue identity and reuse.
7. Lifecycle state transitions.
8. Analysis traversal depth, cycle handling and result limits.
9. Analysis result retention.
10. Import duplicate detection and conflict resolution.
11. Recommendation review lifecycle.
12. External source identity and provenance.
13. AI conversation-context persistence and provider data policy.

## 13. Scope and Governance

This glossary does not define:

- Database tables or columns.
- Java classes or package structures.
- REST resources or API payloads.
- User-interface structures.
- Infrastructure or deployment topology.
- Detailed persistence mechanisms.

Those concerns belong to subsequent domain modeling, application architecture and technical design.

Changes to confirmed domain concepts must remain consistent with approved requirements and accepted ADRs.

Proposed or unresolved concepts must not silently become implementation commitments.