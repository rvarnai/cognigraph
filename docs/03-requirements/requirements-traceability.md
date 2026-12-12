# Cognigraph — Requirements Traceability

**Version:** 1.0
**Status:** Proposed
**Project:** Cognigraph

The Functional Requirements, Non-Functional Requirements and Use Cases
documents are approved. This traceability document remains proposed and
work in progress; the mappings in it have not yet been established.

## 1. Purpose

This document establishes traceability between the functional
requirements, non-functional requirements and use cases of
Cognigraph.

It provides a consistent overview of how the defined
requirements are addressed by system functionality and
which quality attributes apply to the system.

The document supports:

- Requirements coverage analysis.
- Identification of missing or insufficiently specified
  functionality.
- Identification of requirements without corresponding
  use cases.
- Validation of functional and non-functional requirements.
- Consistency reviews during architecture and implementation.

## 2. Traceability Principles

The following principles govern requirements traceability:

- Every functional requirement should be justified by
  one or more use cases or an explicit system-level need.
- Use cases should be supported by relevant functional
  requirements.
- Non-functional requirements may apply to individual
  use cases, multiple use cases or the entire system.
- Requirements without direct use case mappings must
  have their scope explicitly documented.
- Traceability relationships must reflect actual
  requirements and system behavior.
- Missing relationships must not be introduced merely
  to achieve complete mapping coverage.
- Traceability must be maintained as requirements evolve.

## 3. Functional Requirements Traceability

This section maps functional requirements to the use cases
that describe the corresponding system behavior.

Each functional requirement should reference one or more
use cases where applicable.

Requirements representing system-level capabilities
or supporting functionality may not require a dedicated
use case.

| Functional Requirement | Related Use Cases |
|---|---|
| FR-001–FR-048 | To be established during traceability review |

The mapping shall be refined to individual requirement
identifiers during the initial traceability review.

Requirements without direct use case mappings shall be
documented and justified.

## 4. Non-Functional Requirements Traceability

This section identifies the applicability of non-functional
requirements.

Non-functional requirements may apply to the entire system,
specific functional areas or individual use cases.

The following applicability classifications are used:

| Applicability | Meaning |
|---|---|
| System-wide | Applies across the entire application. |
| Functional Area | Applies to a specific functional capability or group of capabilities. |
| Use Case | Applies to one or more specific use cases. |

| Non-Functional Requirement | Applicability |
|---|---|
| NFR-001–NFR-039 | To be established during traceability review |

System-wide requirements do not need to be repeated
for every individual use case.

## 5. Coverage Gaps

This section records identified gaps between functional
requirements, non-functional requirements and use cases.

Gaps may include:

- Functional requirements without corresponding use cases.
- Use cases without sufficient functional requirements.
- Capabilities without appropriate quality requirements.
- Requirements that are ambiguous or insufficiently specified.
- Missing acceptance criteria or verification approaches.

| Requirement / Capability | Observation | Proposed Action | Status |
|---|---|---|---|
| To be determined | Initial traceability review pending | Review FR-001–FR-048 against UC-001–UC-013 | Open |

Identified gaps shall be reviewed and resolved or explicitly
accepted as limitations.

## 6. Traceability Review

Traceability shall be reviewed whenever approved requirements
or use cases are introduced, modified or removed.

The review shall consider:

- Newly introduced requirements.
- Modified requirement priorities or acceptance criteria.
- New or modified use cases.
- Requirements without corresponding use cases.
- Use cases without sufficient functional requirements.
- Changes affecting non-functional requirement applicability.

Unmapped requirements and unsupported use cases must be
explicitly reviewed.

The requirements traceability document shall be updated
after meaningful changes to the approved requirements baseline.