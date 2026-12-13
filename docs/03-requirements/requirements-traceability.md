# Cognigraph — Requirements Traceability

**Version:** 1.0
**Status:** Proposed
**Project:** Cognigraph

The Functional Requirements, Non-Functional Requirements and Use Cases documents are approved.

This traceability document is proposed and remains under development. Initial architectural mappings have been identified, but they have not yet been individually validated against the approved requirements baseline.

## 1. Purpose

This document establishes traceability between the functional requirements, non-functional requirements and use cases of Cognigraph.

It provides a consistent overview of how the defined requirements are addressed by system functionality and which quality attributes apply to the system.

The document supports:

- Requirements coverage analysis.
- Identification of missing or insufficiently specified functionality.
- Identification of requirements without corresponding use cases.
- Validation of functional and non-functional requirements.
- Consistency reviews during architecture and implementation.

## 2. Traceability Principles

The following principles govern requirements traceability:

- Every functional requirement should be justified by one or more use cases or an explicit system-level need.
- Use cases should be supported by relevant functional requirements.
- Non-functional requirements may apply to individual use cases, multiple use cases or the entire system.
- Requirements without direct use case mappings must have their scope explicitly documented.
- Traceability relationships must reflect actual requirements and system behavior.
- Missing relationships must not be introduced merely to achieve complete mapping coverage.
- Traceability must be maintained as requirements evolve.
- Architectural mappings must reflect the proposed architecture and its established module and aggregate ownership boundaries.
- Verification methods must be distinguishable from actual verification results.

## 3. Functional Requirements Traceability

This section establishes traceability between individual functional requirements and the use cases describing the corresponding system behavior.

Every functional requirement must be:

- Mapped to one or more use cases; or
- Explicitly justified as a system-level requirement that does not require a dedicated use case.

Every use case must be supported by one or more functional requirements or an explicitly documented system-level capability.

### 3.1 Functional Requirements to Use Cases

The following table establishes the initial mapping between
individual functional requirements and their supporting use cases.

Mappings are proposed and must be validated against the
approved use case descriptions.

| Requirement | Requirement Description | Use Cases | Mapping Status |
|---|---|---|---|
| FR-001 | Architecture Landscape Management | UC-001 | Proposed |
| FR-002 | Architecture Component Types | UC-001 | Proposed |
| FR-003 | Architecture Component Details | UC-001, UC-002 | Proposed |
| FR-004 | Architecture Landscape Search | UC-006 | Proposed |
| FR-005 | Architecture Landscape Filtering | UC-006 | Proposed |
| FR-006 | Relationship Types | UC-003 | Proposed |
| FR-007 | Relationship Management | UC-003 | Proposed |
| FR-008 | Relationship Metadata | UC-003 | Proposed |
| FR-009 | Relationship Validation | UC-003 | Proposed |
| FR-010 | Architecture Landscape Visualization | UC-006 | Proposed |
| FR-011 | Dependency Visualization | UC-004 | Proposed |
| FR-012 | Dependency Navigation | UC-004 | Proposed |
| FR-013 | Visualization Filtering | UC-006 | Proposed |
| FR-014 | Visualization Scope Control | UC-004 | Proposed |
| FR-015 | Direct Dependency Analysis | UC-004 | Proposed |
| FR-016 | Transitive Dependency Analysis | UC-004 | Proposed |
| FR-017 | Dependency Path Explanation | UC-004 | Proposed |
| FR-018 | Impact Analysis | UC-005 | Proposed |
| FR-019 | Impact Analysis Results | UC-005 | Proposed |
| FR-020 | Impact Analysis Scope | UC-005 | Proposed |
| FR-021 | Business Impact Context | UC-005 | Proposed |
| FR-022 | Impact Analysis Reproducibility | UC-005 | Proposed |
| FR-023 | Application Lifecycle Management | UC-009 | Proposed |
| FR-024 | Technology Information | UC-009 | Proposed |
| FR-025 | Technology Lifecycle Assessment | UC-009 | Proposed |
| FR-026 | Ownership Management | UC-007 | Proposed |
| FR-027 | Governance Information | UC-009 | Proposed |
| FR-028 | Architecture Data Import | UC-013 | Proposed |
| FR-029 | Import Validation | UC-013 | Proposed |
| FR-030 | Import Error Reporting | UC-013 | Proposed |
| FR-031 | Import Preview | UC-013 | Proposed |
| FR-032 | Integration Extensibility | UC-013 | Proposed |
| FR-033 | Natural-Language Architecture Queries | UC-010 | Proposed |
| FR-034 | Graph-Grounded Architecture Answers | UC-010 | Proposed |
| FR-035 | Evidence and Source References | UC-010, UC-011 | Proposed |
| FR-036 | AI Query Limitations | UC-010 | Proposed |
| FR-037 | AI Provider Independence | UC-010 | Proposed |
| FR-038 | User Authentication | System-wide | Proposed |
| FR-039 | Role-Based Access Control | System-wide | Proposed |
| FR-040 | Authorization Enforcement | System-wide | Proposed |
| FR-041 | User Management | System-level capability | Proposed |
| FR-042 | Architecture Change History | UC-012 | Proposed |
| FR-043 | Architecture Data Provenance | UC-012, UC-013 | Proposed |
| FR-044 | Audit Log Access | UC-012 | Proposed |
| FR-045 | Business Capability Management | UC-008 | Proposed |
| FR-046 | Architecture Recommendation Generation | UC-011 | Proposed |
| FR-047 | Architecture Recommendation Management | UC-011 | Proposed |
| FR-048 | Recommendation Review and Lifecycle | UC-011 | Proposed |

System-wide requirements apply across multiple use cases
and do not necessarily require dedicated use cases.

FR-041 represents supporting administrative functionality.
A dedicated user-management use case is not currently identified.

The proposed mappings must be validated against the detailed
use case descriptions before being considered established.

### 3.2 Functional Requirements to Architecture

This mapping identifies how approved functional requirements are realized by the proposed architecture.

| Requirement | Architectural Module | Aggregate | Architectural Element | Verification Method | Mapping Status |
|---|---|---|---|---|---|
| FR-001 | Architecture Landscape | Architecture Component | Landscape and component management | Functional and integration tests | Proposed |
| FR-002 | Architecture Landscape | Architecture Component | Component type model and extensibility | Unit and integration tests | Proposed |
| FR-003 | Architecture Landscape | Architecture Component | Component lifecycle and persistence | Functional and integration tests | Proposed |
| FR-004 | Visualization and Search; Architecture Landscape | Architecture Component | Component search and retrieval | Functional and integration tests | Proposed |
| FR-005 | Visualization and Search; Architecture Landscape | Architecture Component | Component filtering and query projections | Functional and integration tests | Proposed |
| FR-006 | Relationships | Architecture Relationship | Relationship type definitions and semantics | Unit and integration tests | Proposed |
| FR-007 | Relationships | Architecture Relationship | Relationship management | Functional and integration tests | Proposed |
| FR-008 | Relationships | Architecture Relationship | Relationship metadata and provenance | Unit and integration tests | Proposed |
| FR-009 | Relationships | Architecture Relationship | Relationship validation and uniqueness constraints | Unit and integration tests | Proposed |
| FR-010 | Visualization and Search | None | Architecture landscape visualization | Functional and integration tests | Proposed |
| FR-015 | Dependency and Impact Analysis | Analysis Execution | Dependency traversal | Functional and performance tests | Proposed |
| FR-022 | Dependency and Impact Analysis; Change History and Provenance | Analysis Execution; Architecture Version | Historical analysis explanation | Integration tests | Proposed |
| FR-028 | Import and Integration | Coordinated aggregates | Import processing | Integration tests | Proposed |
| FR-033 | AI Architecture Assistant | No independent aggregate | AI provider integration | Integration tests | Proposed |
| FR-038 | Identity and Access | User | Authentication and authorization | Security tests | Proposed |
| FR-042 | Change History and Provenance | Architecture Change | Change recording | Integration tests | Proposed |
| FR-046 | Architecture Recommendations | Recommendation | Recommendation management | Functional tests | Proposed |

The architectural mapping must be completed for all individual functional requirements.

A requirement may map to multiple modules or architectural elements.

A requirement may involve multiple aggregates.

Each aggregate has exactly one owning module. Architectural modules may support requirements without owning independent domain aggregates.

Cross-module interactions must use the public application interfaces of the respective owning modules.

The absence of an independent aggregate must not be interpreted as the absence of architectural responsibility.

Mapping status describes the maturity of the architectural mapping, not implementation or test completion.

### 3.3 Mapping Status Definitions

| Status | Meaning |
|---|---|
| Pending | Mapping has not yet been established. |
| Proposed | A mapping has been identified but not validated. |
| Validated | The mapping has been reviewed and accepted. |
| Not Applicable | No direct mapping exists and the reason is documented. |

These statuses describe traceability maturity only.

### 3.4 Verification Method Clarification

Verification methods identify how a requirement is intended to be verified.

They do not indicate that verification has been implemented, executed or passed.

Verification results and evidence are maintained in the appropriate testing documentation.

## 4. Non-Functional Requirements Traceability

This section establishes the applicability of individual non-functional requirements to the proposed architecture.

Non-functional requirements may apply to:

- The entire system.
- One or more architectural modules.
- Specific architectural elements.
- One or more use cases.

### 4.1 Applicability Classification

| Applicability | Meaning |
|---|---|
| System-wide | Applies across the entire application. |
| Architectural Area | Applies to a specific architectural capability or component. |
| Use Case | Applies to one or more specific use cases. |

### 4.2 Non-Functional Requirements Mapping

| Requirement | Applicability | Architectural Element | Realization | Verification Method | Mapping Status |
|---|---|---|---|---|---|
| NFR-002 | Architectural Area | Dependency and Impact Analysis | Bounded traversal and PostgreSQL queries | Performance benchmark | Proposed |
| NFR-005 | System-wide | Backend deployment | Stateless application instances and shared PostgreSQL | Deployment and scalability tests | Proposed |
| NFR-016 | System-wide | Operations Architecture | Backup and recovery procedures | Restoration exercise | Proposed |
| NFR-020 | System-wide | Module Architecture | Explicit module boundaries | Architecture tests | Proposed |

The table must contain individual NFR identifiers.

Every individual NFR must be mapped or explicitly documented as not applicable, with justification.

System-wide requirements do not need to be repeated for every individual use case.

Mapping status does not indicate that the corresponding implementation or verification has been completed.

## 5. Use Case Traceability

This section identifies the architectural responsibilities supporting each approved use case.

Each use case must identify:

- One primary architectural module responsible for coordinating the principal use-case behavior.
- Zero or more supporting architectural modules.
- One or more supporting functional requirements.
- The principal architectural elements involved.

| Use Case | Functional Requirements | Primary Module | Supporting Modules | Principal Architecture Elements |
|---|---|---|---|---|
| UC-001 | FR-001, FR-002, FR-003 | Architecture Landscape | Identity and Access | Component management |
| UC-002 | FR-001, FR-002, FR-003 | Architecture Landscape | Identity and Access | Component management |
| UC-003 | FR-006, FR-007, FR-008, FR-009 | Relationships | Architecture Landscape | Relationship management and validation |
| UC-004 | To be established | Dependency and Impact Analysis | Relationships, Architecture Landscape | Dependency analysis |
| UC-005 | To be established | Dependency and Impact Analysis | Relationships, Architecture Landscape | Impact analysis |
| UC-006 | FR-004, FR-005, FR-010 | Visualization and Search | Architecture Landscape, Relationships | Architecture search, filtering and visualization |
| UC-007 | To be established | Governance and Lifecycle | Architecture Landscape | Ownership management |
| UC-008 | To be established | Governance and Lifecycle | Architecture Landscape | Business capability management |
| UC-009 | To be established | Governance and Lifecycle | Architecture Landscape | Lifecycle management |
| UC-010 | To be established | AI Architecture Assistant | Dependency and Impact Analysis | AI-assisted exploration |
| UC-011 | To be established | Architecture Recommendations | Dependency and Impact Analysis, Governance and Lifecycle | Recommendation management |
| UC-012 | To be established | Change History and Provenance | Architecture Landscape, Relationships | Architecture history |
| UC-013 | To be established | Import and Integration | Architecture Landscape, Relationships | Architecture data import |

The mappings must be validated against the approved use case descriptions.

Supporting modules do not necessarily own aggregates.

A use case may coordinate operations across multiple aggregate-owning modules through their public application interfaces.

## 6. Coverage Gaps

This section records identified gaps between approved requirements, use cases and architectural realization.

Gaps may include:

- Functional requirements without corresponding use cases.
- Use cases without sufficient functional requirements.
- Requirements without architectural realization.
- Requirements without appropriate verification methods.
- Ambiguous or insufficiently specified requirements.
- Architectural elements without requirement justification.

| Gap ID | Affected Requirement / Use Case | Observation | Proposed Action | Status |
|---|---|---|---|---|
| RT-G01 | Pending review | Individual FR-to-UC mappings have not been validated | Complete functional traceability review | Open |
| RT-G02 | Pending review | Individual NFR applicability mappings have not been validated | Complete NFR traceability review | Open |
| RT-G03 | Pending review | Architectural realization coverage has not been validated | Review FR-to-architecture mappings | Open |

Identified gaps must be resolved or explicitly accepted as documented limitations.

No requirement shall be considered covered solely because it belongs to a mapped requirement category.

## 7. Traceability Review

Traceability shall be reviewed whenever approved requirements or use cases are introduced, modified or removed.

The review shall consider:

- Newly introduced requirements.
- Modified requirement priorities or acceptance criteria.
- New or modified use cases.
- Requirements without corresponding use cases.
- Use cases without sufficient functional requirements.
- Changes affecting non-functional requirement applicability.

Unmapped requirements and unsupported use cases must be explicitly reviewed.

The requirements traceability document shall be updated after meaningful changes to the approved requirements baseline.

### 7.1 Review Responsibility

The Product Owner is responsible for confirming functional requirement and use-case intent.

The Solution Architect is responsible for validating architectural realization and module mappings.

The verification approach must be reviewed against the approved Non-Functional Requirements and Test Strategy.

### 7.2 Review Evidence

Meaningful traceability reviews should record:

- Review date.
- Reviewed requirements baseline.
- Reviewed architecture baseline.
- Identified gaps.
- Accepted deviations.
- Review outcome.

Review reports are maintained separately from this document.