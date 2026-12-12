# ADR-001: Modular Monolith Architecture

**Status:** Accepted
**Date:** 2026-12-12
**Decision Owners:** Cognigraph Project Owner

## 1. Context

Cognigraph is an Enterprise Architecture Knowledge Graph
and AI-assisted Impact Analysis Platform.

The project is a professional reference implementation
intended to demonstrate enterprise software architecture,
engineering practices and architecture intelligence
capabilities.

The application consists of several functional areas:

- Architecture Landscape Management.
- Architecture Component Management.
- Dependency and Relationship Management.
- Architecture Visualization.
- Dependency and Impact Analysis.
- Architecture Governance.
- AI-Assisted Architecture Intelligence.
- User and Access Management.
- Auditability and Change History.

These capabilities have different responsibilities but
belong to the same overall business domain.

Several architectural styles could be considered:

- Monolithic architecture.
- Modular monolithic architecture.
- Microservices architecture.
- Service-oriented architecture.

The architecture must provide clear separation of concerns
and maintainability without introducing unnecessary
distributed-system complexity.

The initial project scope does not require independent
deployment, scaling or operational management of individual
business capabilities.

## 2. Decision Drivers

- Establish clear architectural boundaries and separation
  of responsibilities.
- Keep the implementation manageable for a focused
  reference project.
- Avoid unnecessary distributed-system complexity.
- Support independent development and testing of
  application modules.
- Maintain clear dependency rules between modules.
- Allow the domain model to evolve without fundamental
  architectural restructuring.
- Support automated testing and continuous integration.
- Demonstrate sound architectural judgement and
  professional engineering practices.

## 3. Considered Options

### Option 1: Traditional Monolithic Architecture

The application is implemented as a single deployable
unit without explicitly enforced internal module boundaries.

**Advantages:**

- Simple initial project structure.
- Straightforward development and deployment.
- Low operational complexity.
- Easy local execution.

**Disadvantages:**

- Responsibilities can become tightly coupled.
- Internal dependencies may become difficult to manage.
- Changes in one functional area can affect unrelated areas.
- Architectural boundaries are difficult to enforce.
- Long-term maintainability can deteriorate.

### Option 2: Modular Monolith

The application is implemented as a single deployable
unit consisting of clearly defined functional modules.

Each module has explicit responsibilities and controlled
dependencies.

Modules communicate through defined interfaces rather
than accessing each other's internal implementation
directly.

**Advantages:**

- Clear separation of responsibilities.
- Controlled dependencies between modules.
- Single deployment unit.
- Lower operational complexity than microservices.
- Straightforward local development and debugging.
- Supports automated architecture tests.
- Allows individual modules to evolve independently
  within the application.
- Provides a potential foundation for future extraction
  of services if justified by actual requirements.

**Disadvantages:**

- Requires discipline to maintain module boundaries.
- Modules share the same application runtime.
- Independent deployment and scaling are not supported.
- Incorrect dependency management can gradually
  undermine modularity.

### Option 3: Microservices Architecture

The application is divided into independently deployable
services, each responsible for a specific business
capability or bounded context.

Services communicate through APIs or messaging.

**Advantages:**

- Independent deployment of services.
- Independent scaling of individual capabilities.
- Technology flexibility between services.
- Potential organizational autonomy for development teams.
- Explicit service boundaries.

**Disadvantages:**

- Increased infrastructure and operational complexity.
- Distributed communication and failure handling.
- More complicated data consistency.
- Additional security and observability requirements.
- More demanding integration and deployment testing.
- Unnecessary complexity for the initial project scope.

## 4. Decision

Cognigraph will use a Modular Monolith architecture.

The backend will be implemented as a single deployable
application consisting of clearly defined functional
modules.

Each module shall:

- Have a clearly defined responsibility.
- Encapsulate its internal implementation.
- Expose explicitly defined interfaces.
- Minimize dependencies on other modules.
- Avoid direct access to the internal implementation
  of other modules.

The architecture shall distinguish between:

- Domain logic.
- Application orchestration.
- Infrastructure concerns.
- External interfaces.

The initial backend module boundaries will be derived
from the Cognigraph domain and functional requirements.

The frontend and backend shall be implemented as
separate applications with clearly defined
responsibilities.

The frontend shall be responsible for presentation,
user interaction and client-side application state.

The backend shall be responsible for business logic,
application orchestration, authorization, data access
and integration with external services.

Communication between frontend and backend shall use
a documented API contract.

The frontend shall not access persistence infrastructure
directly.

The application shall not introduce independently
deployable backend services unless justified by
a concrete architectural requirement.

## 5. Consequences

### Positive Consequences

- Clear application structure and responsibilities.
- Reduced coupling between functional areas.
- Simpler deployment and local development.
- Lower operational complexity than microservices.
- Easier integration testing.
- Controlled evolution of the domain model.
- Clear separation between business logic and
  infrastructure concerns.
- Demonstrates professional architectural discipline.

### Negative Consequences

- Module boundaries require continuous enforcement.
- All backend modules share the same deployment lifecycle.
- Independent scaling of individual modules is not supported.
- Poorly controlled dependencies could undermine
  the modular architecture.

### Risks and Mitigations

- **Risk:** Modules gradually become tightly coupled.

  **Mitigation:** Define explicit module interfaces and
  enforce dependency rules through architecture tests.

- **Risk:** Modules access each other's internal
  implementation directly.

  **Mitigation:** Encapsulate module internals and expose
  only explicitly defined public interfaces.

- **Risk:** The architecture becomes unnecessarily
  complicated through excessive abstraction.

  **Mitigation:** Introduce abstractions only where
  justified by actual responsibilities or requirements.

- **Risk:** Microservices are introduced prematurely
  because of technology trends rather than business needs.

  **Mitigation:** Keep the initial backend as one deployable
  application. Reconsider service extraction only when
  independent deployment, scaling or organizational
  requirements justify it.

## 6. References

- Product Vision: `../../01-product/product-vision.md`
- Architecture Principles: `../architecture-principles.md`
- Functional Requirements: `../../03-requirements/functional-requirements.md`
- Non-Functional Requirements: `../../03-requirements/non-functional-requirements.md`
- ADR-002: Architecture Data Strategy
- ADR-004: Deployment Model
- ADR-005: Technology Stack