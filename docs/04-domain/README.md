# Cognigraph — Domain Engineering

## Purpose

This directory contains the conceptual domain documentation for Cognigraph.
It establishes the domain language and conceptual structure before
implementation-specific modeling.

The domain model does not define database tables, Java classes, REST APIs or
infrastructure.

## Domain Documents

| Document | Description | Status |
|---|---|---|
| [Domain Glossary](domain-glossary.md) | Defines the important domain concepts and their traceability. | Proposed — v1.0 |
| [Conceptual Domain Model](domain-model.md) | Describes domain concepts, relationships, cardinalities and constraints. | Proposed — v1.0 |

## Relationships to Requirements and Architecture

- The approved Product Vision and Problem Statement establish the business
  motivation and problem domain.
- The approved Functional Requirements, Non-Functional Requirements and
  Use Cases define the confirmed domain behavior and unresolved questions.
- [Requirements Traceability](../03-requirements/requirements-traceability.md)
  is proposed and incomplete; it does not yet provide full FR/UC mappings.
- [Architecture Principles](../02-architecture/architecture-principles.md)
  provides cross-cutting domain and documentation principles.
- [Architecture Decisions](../02-architecture/decisions/README.md),
  including ADR-001 through ADR-007, establish the accepted architectural
  baseline.
- [Architecture Blueprint v0.1](../02-architecture/architecture-blueprint.md)
  and the [Architecture Review Report](../02-architecture/architecture-review-report.md)
  provide architectural context for the conceptual model.

## Status and Next Steps

The glossary and conceptual model are proposals for peer architectural
review. They do not approve or resolve requirements by themselves.

Before implementation modeling, unresolved questions about component
attributes, relationship types and validity periods, ownership history,
technology catalogue semantics, and analysis retention should be reviewed.