# ADR-007: Architecture Data Versioning and Impact Analysis Reproducibility

**Status:** Accepted
**Date:** 2026-12-12
**Decision Owners:** Cognigraph Project Owner

## 1. Context

Cognigraph supports impact analysis across architecture components and
their relationships.

FR-022 requires the system to retain sufficient information about an
analysis to reproduce or explain its results against the corresponding
architecture data version.

The approved requirements also establish:

- FR-015–FR-022 for impact analysis.
- FR-042–FR-044 for change history, provenance and auditability.
- UC-012 for reviewing architecture change history.
- NFR-013 for data integrity.
- NFR-014 for transactional consistency.
- NFR-024 for structured logging.

ADR-002 establishes PostgreSQL as the initial persistence technology
and defines the architecture data persistence strategy.

ADR-006 establishes the authorization model governing who can modify
architecture information and perform administrative operations.

The system therefore needs a consistent way to identify architecture
data changes and associate impact analysis executions with the
architecture data state against which they were performed.

Full historical reconstruction of the architecture model would introduce
additional persistence and domain-model complexity. The initial
implementation should provide sufficient information to explain
historical analysis results without requiring complete historical
database snapshots.

## 2. Decision Drivers

- Identify the architecture data state used by an impact analysis.
- Preserve the context of previously executed analyses.
- Support explanation of historical analysis results.
- Maintain consistency between architecture changes and version identifiers.
- Avoid unnecessary historical storage complexity.
- Preserve the ability to introduce full historical reconstruction later.
- Use the existing PostgreSQL persistence strategy.
- Maintain consistency with the architecture change-history model.

## 3. Considered Options

### Option 1: Timestamp-Based Identification

Architecture changes and analysis executions are identified using
timestamps.

**Advantages:**

- Simple to implement.
- Requires little additional persistence infrastructure.
- Timestamps are already useful for audit and change history.

**Disadvantages:**

- Timestamps alone do not provide a reliable logical version identifier.
- Multiple changes can occur within the same timestamp precision.
- Reconstructing the exact architecture state associated with a timestamp
  can be difficult.
- Does not provide a clear reference for future historical reconstruction.

### Option 2: Sequential Architecture Data Versioning

The system maintains a monotonically increasing architecture data version.

Each committed architecture modification advances the version.

Impact analysis executions record the architecture data version against
which they were performed.

**Advantages:**

- Provides an explicit logical identifier for architecture data states.
- Makes historical analysis records easier to interpret.
- Does not require complete architecture snapshots.
- Supports future historical reconstruction.
- Fits the existing relational persistence strategy.

**Disadvantages:**

- Requires coordinated version updates with architecture modifications.
- Introduces additional consistency requirements.
- Does not independently preserve historical architecture states.

### Option 3: Complete Historical Architecture Snapshots

The system preserves complete architecture data snapshots for each
relevant version.

Impact analysis executions reference the corresponding snapshot.

**Advantages:**

- Supports historical architecture reconstruction.
- Allows analysis to be repeated against preserved historical data.
- Provides a strong foundation for historical comparisons.

**Disadvantages:**

- Introduces additional storage requirements.
- Increases persistence and lifecycle complexity.
- Requires snapshot creation, retention and retrieval mechanisms.
- Is potentially excessive for the initial implementation.

## 4. Decision

Cognigraph will use sequential architecture data versioning for the
initial implementation.

Each successfully committed architecture modification shall advance
a monotonically increasing architecture data version.

Every impact analysis execution shall record the architecture data
version used during its execution.

The system shall retain sufficient analysis metadata and results to
explain historical analysis executions.

Full historical architecture reconstruction and complete architecture
snapshots are outside the initial implementation scope.

The selected approach satisfies the explainability aspect of FR-022.
It does not guarantee that historical analyses can be rerun against
the exact historical architecture state.

## 5. Architecture Data Versioning

### 5.1 Version Identifier

The system shall maintain a monotonically increasing version identifier
for the architecture landscape.

The version shall:

- Be unique within the architecture landscape.
- Increase when an architecture modification is successfully committed.
- Remain unchanged when an operation does not modify architecture data.
- Be updated consistently with the corresponding architecture transaction.

Example:

| Event | Architecture Version |
|---|---:|
| Initial architecture data | 1 |
| Component created | 2 |
| Relationship created | 3 |
| Component updated | 4 |
| Impact analysis executed | 4 |
| Component deleted | 5 |

The version identifies the logical state of architecture data rather
than an individual database record.

### 5.2 Version Update Consistency

Architecture data modifications and version advancement shall be
transactionally consistent.

A failed or rolled-back architecture modification shall not advance
the architecture data version.

Multiple modifications performed within one transaction shall advance
the version only once.

Operations that do not modify architecture data shall not advance
the version.

### 5.3 Change History Association

Architecture change-history records should reference the architecture
data version associated with the committed modification.

This provides a relationship between:

- Architecture data versions.
- Recorded architecture changes.
- Historical impact analysis executions.

The existing change-history mechanism remains the source of information
about individual architecture modifications.

## 6. Impact Analysis Records

### 6.1 Analysis Metadata

Every completed impact analysis shall retain sufficient metadata
to explain its execution.

The initial implementation shall record:

- Unique analysis identifier.
- Initiating user.
- Execution timestamp.
- Architecture data version.
- Starting component or components.
- Analysis direction.
- Traversal depth, where applicable.
- Relationship types included.
- Other parameters that materially influence the analysis.
- Analysis result.

### 6.2 Result Preservation

The system shall retain the result of a completed impact analysis.

The stored result shall allow users to inspect the outcome of the
original analysis without requiring the analysis to be executed again.

The result shall be associated with the architecture data version
and analysis parameters used during execution.

### 6.3 Historical Analysis Inspection

Users with appropriate permissions shall be able to inspect historical
impact analysis records.

Historical analysis inspection shall distinguish between:

- The architecture data version used during the original execution.
- The current architecture data version.
- The original analysis parameters.
- The originally recorded result.

The system shall not imply that a historical analysis can be rerun
against its original architecture state unless that capability is
implemented separately.

## 7. Consequences

### Positive Consequences

- Architecture data states receive explicit logical identifiers.
- Historical impact analysis executions can be explained.
- Analysis results remain available after subsequent architecture changes.
- Versioning integrates with the existing change-history mechanism.
- The implementation avoids the complexity of complete historical snapshots.
- The architecture can evolve toward full historical reconstruction.

### Negative Consequences

- Historical architecture states cannot necessarily be reconstructed.
- Stored analysis results consume additional persistence capacity.
- Architecture modifications require coordinated version advancement.
- Versioning introduces additional transactional consistency requirements.
- Changes to analysis algorithms may affect the ability to reproduce
  previous results exactly.

### Risks and Mitigations

- **Risk:** Architecture modifications occur without advancing the version.

  **Mitigation:** Centralize version advancement within the architecture
  modification transaction and verify it through automated tests.

- **Risk:** An analysis is associated with an incorrect architecture version.

  **Mitigation:** Capture the architecture version consistently when
  executing the analysis and retain it with the analysis record.

- **Risk:** Historical results are mistaken for results against the
  current architecture.

  **Mitigation:** Display the original architecture version and execution
  timestamp when presenting historical analysis results.

- **Risk:** Future requirements demand complete historical reconstruction.

  **Mitigation:** Preserve explicit version identifiers and change-history
  associations to support a future temporal persistence strategy.

## 8. Requirements References

- FR-015: Dependency Analysis
- FR-016: Impact Analysis
- FR-017: Dependency Traversal
- FR-018: Impact Analysis Visualization
- FR-019: Impact Analysis Filtering
- FR-020: Impact Analysis Results
- FR-021: Impact Analysis Explanation
- FR-022: Impact Analysis Reproducibility
- FR-042: Architecture Change History
- FR-043: Change Provenance
- FR-044: Auditability
- NFR-013: Data Integrity
- NFR-014: Transactional Consistency
- NFR-024: Structured Logging

## 9. Related Architecture Decisions

- ADR-001: Modular Monolith Architecture
- ADR-002: Architecture Data Strategy
- ADR-005: Technology Stack
- ADR-006: Authorization and Access Control Model