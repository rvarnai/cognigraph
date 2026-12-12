# Cognigraph — Agent Instructions

## 1. Project Overview

Cognigraph is an Enterprise Architecture Intelligence Platform.

Its purpose is to connect enterprise applications, services, databases, teams, interfaces and infrastructure into a unified architecture knowledge graph.

The platform enables organizations to:
- Understand their enterprise application landscape.
- Analyze dependencies between architectural components.
- Assess the impact of architectural changes.
- Govern technology lifecycles and architecture standards.
- Query enterprise architecture information using AI assistance.

The project is currently in its initial product definition and architectural design phase.

## 2. Project Ownership

The human project owner is responsible for:
- Product direction.
- Architectural decisions.
- Technology selection.
- Approval of significant design changes.
- Final acceptance of implementations.

AI agents act as development assistants and architectural collaborators.

Do not independently redefine product requirements or make significant architectural decisions.

## 3. Architectural Principles

Follow these principles throughout development:

- Architecture before implementation.
- Clear separation of concerns.
- High cohesion and low coupling.
- Explicit architectural boundaries.
- Maintainability over unnecessary complexity.
- Security by design.
- Observability by design.
- Automated testing.
- Documentation as part of implementation.

Prefer simple, well-structured solutions over premature complexity.

## 4. Technology Stack

ADR-005 defines the accepted initial technology stack:

### Backend
- Java 25 LTS
- Spring Boot, using the latest stable release that officially supports Java 25
- Maven
- REST APIs

### Frontend
- React
- TypeScript

### Data
- PostgreSQL as the sole initial persistence technology

### Infrastructure
- Docker and Docker Compose
- GitHub Actions for build and quality workflows
- Kubernetes is not mandatory for the initial implementation

### AI
- OpenAI-compatible API integration where appropriate.

See [ADR-005: Technology Stack](docs/02-architecture/decisions/ADR-005-technology-stack.md).

Do not introduce additional technologies without justification.

## 5. Architecture Governance

Architecture documentation is maintained under `docs/`.

Significant architectural decisions must be documented as Architecture Decision Records (ADRs).

Before implementing a significant architectural change:

1. Review the existing architecture documentation.
2. Identify affected components and boundaries.
3. Evaluate alternatives.
4. Explain the trade-offs.
5. Obtain approval from the project owner.
6. Document the decision.

Never silently contradict an existing ADR.

## 6. Development Standards

When implementing software:

- Follow established language conventions.
- Write readable and maintainable code.
- Prefer explicit dependencies.
- Avoid unnecessary abstractions.
- Avoid duplicated business logic.
- Handle errors explicitly.
- Validate external input.
- Keep configuration outside application code.

Do not introduce dependencies without a clear justification.

## 7. Testing Requirements

Implement appropriate automated tests.

Depending on the component, this includes:

- Unit tests.
- Integration tests.
- API tests.
- Architecture tests.
- End-to-end tests.

Do not claim functionality is complete without appropriate verification.

Never remove or weaken existing tests simply to make a build pass.

## 8. Security Requirements

Security must be considered throughout development.

- Never commit secrets or credentials.
- Validate and sanitize external input.
- Apply authentication and authorization where required.
- Follow least-privilege principles.
- Protect sensitive architecture information.
- Avoid exposing internal implementation details through APIs.
- Document relevant security considerations.

## 9. Documentation Requirements

Keep documentation consistent with implementation.

Update relevant documentation when changing:

- Architecture.
- APIs.
- Domain models.
- Configuration.
- Deployment procedures.
- Security controls.

Significant architectural changes require corresponding ADRs.

Do not document planned functionality as implemented functionality.

## 10. Repository Conventions

Follow the existing repository structure.

Keep responsibilities separated between:

- `frontend/`
- `backend/`
- `infrastructure/`
- `scripts/`
- `docs/`

Do not create unnecessary modules, services or directories.

## 11. AI Agent Working Rules

Before starting a task:

1. Read this file.
2. Review the relevant project documentation.
3. Check existing implementation.
4. Understand established architectural decisions.
5. Identify assumptions and unresolved questions.

During implementation:

- Stay within the agreed task scope.
- Do not silently introduce architectural changes.
- Explain important trade-offs.
- Prefer incremental changes.
- Preserve existing functionality.

After implementation:

- Run relevant tests.
- Report what changed.
- Report verification results.
- Identify outstanding issues.
- Update documentation where necessary.

If requirements are ambiguous or an architectural decision is required, ask the project owner before proceeding.

## 12. Current Project Status

Cognigraph is currently in:

**Phase 1 — Product Definition and Architectural Foundation**

No application implementation has started.

The immediate objective is to establish:

- Product vision.
- Problem statement.
- Stakeholder analysis.
- Functional requirements.
- Non-functional requirements.
- Domain model.
- Architecture blueprint.
- Initial Architecture Decision Records.

Do not start application implementation until the initial architectural foundation has been reviewed and approved.