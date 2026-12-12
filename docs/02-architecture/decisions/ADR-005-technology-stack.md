# ADR-005: Technology Stack

**Status:** Accepted
**Date:** 2026-12-12
**Decision Owners:** Cognigraph Project Owner

## 1. Context

Cognigraph requires a technology stack that supports the development of an enterprise-oriented architecture management and intelligence platform.

The application consists of two separately developed applications:

- A frontend responsible for presentation and user interaction.
- A backend responsible for business logic, application orchestration, persistence and external integrations.

The backend follows a modular monolithic architecture, as established in ADR-001.

The initial persistence strategy uses PostgreSQL as the sole persistence technology, as established in ADR-002.

AI capabilities are integrated through a backend-controlled integration layer, as established in ADR-003.

The deployment model is defined in ADR-004.

The technology stack should:

- Support maintainable application development.
- Provide mature enterprise development capabilities.
- Support automated testing.
- Enable reproducible local development.
- Support containerized deployment.
- Provide appropriate security and observability capabilities.
- Avoid unnecessary infrastructure and operational complexity.
- Be accessible for an open-source reference implementation.

The selected technologies should provide a coherent foundation without introducing unnecessary dependencies or premature architectural complexity.

## 2. Decision Drivers

- Enterprise-grade development capabilities.
- Mature and well-supported technologies.
- Clear separation between frontend and backend.
- Compatibility with the modular monolith architecture.
- Strong support for relational persistence.
- Well-defined API contracts.
- Automated testing capabilities.
- Security and authentication integration.
- Provider-independent external API integration.
- Support for AI provider integration.
- Containerization and reproducible development environments.
- Integration with GitHub-based CI/CD.
- Good documentation and developer ecosystem.
- Availability of free or open-source development tools.
- Manageable operational complexity.

## 3. Considered Options

### Option 1: Java and Spring-Based Backend with React Frontend

Use Java and Spring Boot for the backend and React with TypeScript for the frontend.

PostgreSQL provides relational persistence.

The stack uses established enterprise technologies and provides extensive support for testing, security, integration and observability.

**Advantages:**

- Mature enterprise development ecosystem.
- Strong typing and well-established development practices.
- Comprehensive backend framework capabilities.
- Extensive integration and testing support.
- Clear separation between frontend and backend.
- Strong PostgreSQL integration.
- Good support for modular application architectures.
- Broad adoption in enterprise environments.

**Disadvantages:**

- Java and Spring Boot introduce some initial development complexity.
- Spring Boot applications can have relatively high resource consumption.
- Requires familiarity with both Java and TypeScript.
- The Spring ecosystem offers many abstractions that require disciplined use.

### Option 2: TypeScript-Based Full-Stack Architecture

Use TypeScript across frontend and backend technologies, for example React and NestJS.

PostgreSQL provides relational persistence.

**Advantages:**

- One primary programming language across the stack.
- Shared types and development tooling.
- Productive development experience.
- Mature frontend ecosystem.
- Suitable for API-oriented applications.

**Disadvantages:**

- Less aligned with traditional Java-based enterprise environments.
- Different backend ecosystem and development conventions.
- Some enterprise integration requirements may require additional framework selection.
- Less opportunity to demonstrate the Java and Spring ecosystem.

### Option 3: Java and Spring-Based Backend with React Frontend, Using a Technology Stack Optimized for the Initial Scope

Use established enterprise technologies while keeping the initial implementation deliberately focused.

Avoid introducing additional frameworks and infrastructure components unless justified by concrete requirements.

**Advantages:**

- Combines mature enterprise technologies with a modern frontend ecosystem.
- Supports the existing architectural decisions.
- Provides a strong foundation for enterprise-oriented development practices.
- Keeps the initial implementation manageable.
- Allows technologies to be introduced incrementally.
- Supports future architectural evolution without requiring unnecessary infrastructure initially.

**Disadvantages:**

- Requires familiarity with multiple technologies.
- Some enterprise capabilities require additional configuration and integration.
- Technology selection requires discipline to avoid unnecessary dependencies.

## 4. Decision

Cognigraph will use a Java and Spring-based backend and a React and TypeScript frontend.

The selected technology stack is defined below.

### Frontend

**React**

React will be used to implement the presentation layer and user interface.

Responsibilities include:

- Architecture landscape visualization.
- Architecture component management.
- Dependency exploration.
- Impact analysis presentation.
- Architecture search.
- AI assistant interaction.

**TypeScript**

TypeScript will be used as the frontend programming language.

It provides static typing and supports maintainable development of larger frontend applications.

The frontend styling framework will be selected during implementation.

### Backend

**Java 25 LTS**

Java 25 LTS will be used as the backend programming language and runtime baseline.

**Spring Boot**

The backend will use the latest stable Spring Boot release that officially supports Java 25.

The exact Spring Boot version will be defined and maintained in the project build configuration rather than fixed by this architectural decision.

Spring Boot will provide:

- Application configuration.
- Dependency injection.
- REST API implementation.
- Persistence integration.
- Security integration.
- Testing support.
- External service integration.

The backend will follow the modular monolith architecture defined in ADR-001.

### API

**REST**

Frontend and backend communication will use REST APIs.

The APIs shall provide clearly defined resource-oriented interfaces and appropriate HTTP semantics.

**OpenAPI**

OpenAPI specifications will document the backend APIs.

API contracts should support consistent communication between frontend and backend.

### Persistence

**PostgreSQL**

PostgreSQL will be the sole persistence technology for the initial implementation.

Its responsibilities include:

- Architecture entities.
- Architecture relationships.
- Organizational ownership.
- Lifecycle information.
- Governance information.
- User accounts and roles.
- Audit and change history.

The persistence strategy is defined in ADR-002.

**Flyway**

Flyway will manage database schema migrations.

Database changes shall be version-controlled and reproducible across development and deployment environments.

### Security and Authentication

**Spring Security**

Spring Security will provide backend security capabilities.

It will be responsible for:

- Authentication.
- Authorization.
- Endpoint protection.
- Security configuration.
- Role-based access control.

**Application-Managed Authentication**

The initial implementation will use application-managed authentication without requiring an external identity provider.

User accounts and role assignments will be persisted in PostgreSQL.

The authentication implementation shall follow these principles:

- Passwords shall be stored using an appropriate adaptive password hashing algorithm.
- Plaintext passwords shall never be stored.
- Authentication and authorization shall be enforced by the backend.
- Application roles shall determine access to protected functionality.
- A predefined demonstration account may be provisioned for demonstration purposes.
- Public self-registration is not required initially.

The architecture should avoid unnecessary dependencies on a specific authentication provider.

Integration with an external identity provider may be considered in the future if justified by additional requirements.

### External Integrations

**Dedicated Integration Module**

External API communication shall be encapsulated within dedicated backend integration modules.

The internal application logic shall communicate through explicitly defined interfaces rather than depending directly on provider-specific APIs or SDKs.

The integration architecture shall follow these principles:

- Provider-specific implementations shall be isolated behind internal interfaces.
- External API request and response models shall be mapped to internal application models.
- Core domain and application logic shall not depend on external provider types.
- Provider implementations shall be replaceable without requiring changes to core application logic.
- Multiple providers may be supported where justified by functional requirements.
- External API changes shall primarily be handled within the corresponding integration adapters.

This approach shall apply to LLM providers and other external integrations where appropriate.

### AI Integration

The AI integration will follow the architecture defined in ADR-003.

The backend will communicate with LLM providers through the dedicated integration module.

The initial implementation shall support an OpenAI-compatible API interface where appropriate.

Provider-specific communication shall remain isolated from core application logic.

The internal application interfaces shall not expose provider-specific request or response models.

AI capabilities shall remain optional.

### Testing

**JUnit 5**

JUnit 5 will be used for backend unit and integration tests.

**Mockito**

Mockito will support isolated unit testing of backend components.

**Testcontainers**

Testcontainers will support integration testing against real infrastructure dependencies, particularly PostgreSQL.

**Vitest and React Testing Library**

These tools will support frontend unit and component testing.

Automated tests shall be integrated into the CI pipeline.

### Build and Dependency Management

**Maven**

Maven will manage backend dependencies, compilation and build lifecycle.

**npm**

npm will manage frontend dependencies and build scripts.

Dependency versions shall be managed explicitly and consistently.

### Containerization and Local Development

**Docker**

Docker will provide containerization for application components and infrastructure dependencies.

**Docker Compose**

Docker Compose will provide a reproducible local development environment.

The local environment shall support starting the application and its required infrastructure dependencies without requiring external hosting services.

### CI/CD

**GitHub Actions**

GitHub Actions will provide automated build and quality assurance workflows.

The initial CI pipeline shall include:

- Backend compilation.
- Backend automated tests.
- Frontend build.
- Frontend automated tests.
- Basic code quality checks.

Deployment automation may be introduced according to the deployment strategy defined in ADR-004.

### Observability

**OpenTelemetry**

OpenTelemetry will provide instrumentation capabilities for application observability.

The implementation should support:

- Distributed tracing.
- Application metrics.
- Structured logging integration.
- Correlation of requests across application components.

Observability capabilities should be introduced incrementally according to actual requirements.

### Technology Selection Principles

The following principles apply to the selected stack:

- Prefer mature and actively maintained technologies.
- Avoid introducing multiple frameworks for the same responsibility.
- Keep infrastructure requirements manageable.
- Use explicit dependency management.
- Prefer open standards and documented interfaces.
- Avoid unnecessary vendor-specific dependencies.
- Introduce additional technologies only when justified by concrete requirements.
- Keep architectural decisions independent of specific patch and minor dependency versions where possible.

Technology versions and dependency upgrades shall be managed independently of this architectural decision.

## 5. Consequences

### Positive Consequences

- Consistent technology foundation across the application.
- Mature enterprise backend ecosystem.
- Modern and maintainable frontend implementation.
- Clear frontend/backend separation.
- Strong relational database integration.
- Reproducible local development environment.
- Automated build and testing capabilities.
- Application-managed authentication without additional identity infrastructure.
- Provider-independent external API integration.
- Foundation for AI provider integration.
- Good alignment with enterprise software development practices.
- Broad availability of documentation and community support.

### Negative Consequences

- Multiple programming languages and development ecosystems must be maintained.
- Spring Boot introduces additional configuration and runtime complexity.
- The selected stack requires familiarity with multiple tools and frameworks.
- Application-managed authentication introduces security responsibilities within Cognigraph.
- Some infrastructure and observability capabilities require additional setup.
- Dependency upgrades require ongoing maintenance.
- External integration abstractions introduce additional implementation effort.

### Risks and Mitigations

- **Risk:** The technology stack becomes unnecessarily complicated through additional frameworks and libraries.

  **Mitigation:** Introduce dependencies only when they provide clear functional or architectural value.

- **Risk:** Backend modules become tightly coupled through inappropriate framework dependencies.

  **Mitigation:** Maintain explicit module boundaries and enforce architectural dependency rules.

- **Risk:** Frontend and backend API contracts become inconsistent.

  **Mitigation:** Maintain OpenAPI specifications and integrate API validation into the development process.

- **Risk:** Dependencies introduce security vulnerabilities or become unsupported.

  **Mitigation:** Regularly review dependencies, apply security updates and automate dependency checks.

- **Risk:** Local development becomes difficult because of infrastructure dependencies.

  **Mitigation:** Provide Docker Compose configuration and documented setup instructions.

- **Risk:** External API changes affect core application logic.

  **Mitigation:** Isolate external communication behind internal interfaces and provider-specific adapters.

- **Risk:** The application becomes dependent on a specific external AI provider.

  **Mitigation:** Implement provider-specific integrations behind internal abstractions.

- **Risk:** Application-managed authentication contains security vulnerabilities.

  **Mitigation:** Use Spring Security, secure password hashing, appropriate session management and automated security testing.

- **Risk:** The selected technology stack introduces unnecessary operational complexity.

  **Mitigation:** Keep the initial implementation focused on the technologies required by approved requirements.

## 6. References

- Product Vision: `../../01-product/product-vision.md`
- Architecture Principles: `../architecture-principles.md`
- Non-Functional Requirements: `../../03-requirements/non-functional-requirements.md`
- ADR-001: Architecture Style
- ADR-002: Architecture Data Strategy
- ADR-003: AI Integration Strategy
- ADR-004: Deployment Model