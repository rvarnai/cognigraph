# ADR-003: AI Integration Strategy

**Status:** Accepted
**Date:** 2026-12-12
**Decision Owners:** Cognigraph Project Owner

## 1. Context

Cognigraph is an Enterprise Architecture Knowledge Graph and AI-assisted Impact Analysis Platform.

The platform manages structured enterprise architecture information, including:

- Applications.
- Services.
- Databases.
- Interfaces.
- Teams.
- Business capabilities.
- Infrastructure resources.
- Relationships between architecture elements.

Cognigraph aims to provide AI-assisted capabilities that make enterprise architecture information easier to explore, understand and analyze.

Potential AI use cases include:

- Natural-language architecture queries.
- Dependency exploration.
- Impact analysis explanations.
- Architecture risk identification.
- Technology lifecycle assessments.
- Architecture improvement recommendations.

Large Language Models (LLMs) can provide natural-language interaction and reasoning capabilities. However, they must not become an independent or authoritative source of enterprise architecture information.

Architecture facts, dependencies and impact calculations must remain grounded in the actual architecture model maintained by Cognigraph.

The initial implementation uses PostgreSQL as its persistence technology, as established in ADR-002.

The AI integration must therefore work with structured architecture information retrieved through backend application services.

AI capabilities should complement the core platform without becoming a mandatory dependency for architecture management, search or impact analysis.

## 2. Decision Drivers

- Provide natural-language interaction with enterprise architecture information.
- Ensure AI-generated answers are grounded in actual architecture data.
- Keep authoritative architecture analysis within backend application services.
- Separate AI responsibilities from core business logic.
- Prevent unrestricted AI access to persistence infrastructure.
- Provide traceability and explainability for AI-generated answers.
- Support architecture analysis and improvement recommendations.
- Avoid unnecessary AI infrastructure and operational complexity.
- Maintain independence from individual LLM providers.
- Ensure core platform functionality remains available without AI services.
- Address security and confidentiality concerns when integrating external LLM providers.

## 3. Considered Options

### Option 1: No AI Integration

Cognigraph provides conventional architecture management, search, visualization and impact analysis without AI-assisted functionality.

**Advantages:**

- No external AI dependencies.
- Predictable application behavior.
- No LLM-related security or privacy concerns.
- No external AI service costs.
- Simpler implementation and operation.

**Disadvantages:**

- No natural-language architecture interaction.
- Users must understand the available search and analysis capabilities.
- Less intuitive exploration of complex architecture information.
- Missed opportunity to demonstrate practical enterprise AI integration.

### Option 2: Direct LLM Integration

The application sends user questions and relevant architecture information directly to an LLM.

The LLM generates answers based on the provided context.

**Advantages:**

- Relatively simple initial implementation.
- Natural-language interaction.
- Quick integration with existing LLM providers.
- Limited additional backend functionality required initially.

**Disadvantages:**

- Limited control over information retrieval.
- Risk of hallucinated architectural facts.
- Difficult to guarantee complete and accurate dependency analysis.
- Potential exposure of sensitive architecture information.
- Limited separation between authoritative facts and generated explanations.
- Increased coupling between application functionality and LLM behavior.

### Option 3: Backend-Controlled, Architecture-Grounded AI Integration

The LLM is integrated through a dedicated backend module.

The backend controls information retrieval and exposes explicitly defined architecture query capabilities.

The LLM interprets questions and explains results based on retrieved architecture information.

Authoritative dependency analysis, impact calculations and business rules remain within backend application services.

The AI assistant may additionally generate architecture improvement recommendations, clearly distinguished from factual findings.

**Advantages:**

- Answers are grounded in actual architecture information.
- Dependency analysis remains deterministic and testable.
- Clear separation between AI responsibilities and business logic.
- Controlled access to architecture information.
- Better traceability and explainability.
- LLM providers can potentially be replaced without changing core business logic.
- Supports future graph database integration.
- Enables both architecture analysis and AI-assisted recommendations.

**Disadvantages:**

- More implementation effort than direct LLM integration.
- Requires carefully designed retrieval interfaces.
- Requires handling incomplete or ambiguous queries.
- LLM responses still require validation and appropriate safeguards.
- External LLM providers introduce availability, privacy and cost considerations.

## 4. Decision

Cognigraph will use a backend-controlled AI integration architecture.

AI capabilities will be optional and will not be required for the core architecture management, search and impact analysis functionality.

The backend will own all interactions with external LLM providers.

The AI integration shall follow these principles:

**1. Backend-Controlled Integration**

The frontend shall never communicate directly with external LLM providers.

All AI requests shall pass through the Cognigraph backend.

**2. Architecture-Grounded Responses**

AI-generated architecture answers must be based on information retrieved from the Cognigraph architecture model.

The LLM shall not be treated as an authoritative source of architecture information.

**3. Separation of Responsibilities**

The LLM shall be responsible for:

- Interpreting natural-language questions.
- Identifying relevant information requirements.
- Explaining retrieved architecture information.
- Summarizing analysis results.
- Presenting findings in natural language.
- Generating architecture improvement recommendations based on available information.

Backend application services shall remain responsible for:

- Architecture information retrieval.
- Dependency traversal.
- Impact analysis.
- Business rule execution.
- Authorization.
- Validation of requested operations.

**4. Controlled Information Retrieval**

The AI integration module shall access architecture information through explicitly defined backend services and interfaces.

The LLM shall not receive unrestricted database access or execute arbitrary SQL queries.

**5. Traceability and Explainability**

AI-generated answers should reference the underlying architecture entities and relationships used to produce the answer.

The system should distinguish between:

- Retrieved architecture facts.
- Calculated analysis results.
- AI-generated interpretations.
- AI-generated recommendations.

Recommendations shall not be presented as established architectural facts or approved architecture decisions.

**6. Provider Independence**

The AI integration shall be designed to avoid unnecessary dependencies on a specific LLM provider.

Provider-specific integration details shall be isolated from core application logic.

**7. No Autonomous Modifications**

The initial AI assistant shall be read-only.

It shall not independently create, modify or delete architecture information.

Any future AI-assisted modification capability requires explicit user confirmation and appropriate authorization.

**8. No Additional AI Infrastructure Initially**

The initial implementation shall not require a separate vector database or dedicated AI infrastructure.

Structured architecture information will be retrieved through backend application services.

Additional retrieval technologies may be evaluated if future requirements justify their introduction.

**9. Optional AI Capabilities**

Core Cognigraph functionality shall remain available when AI integration is disabled or an external LLM provider is unavailable.

The application shall handle AI service failures gracefully without compromising core architecture management and analysis capabilities.

## 5. Consequences

### Positive Consequences

- AI responses are grounded in actual architecture information.
- Core business logic remains independent of LLM behavior.
- Dependency and impact analysis remain deterministic.
- Reduced risk of fabricated architectural information.
- Controlled access to architecture data.
- Better traceability of AI-generated answers.
- Support for architecture analysis and improvement recommendations.
- LLM provider flexibility.
- AI functionality can be disabled without affecting core platform capabilities.
- Provides a foundation for future graph-based retrieval.

### Negative Consequences

- More implementation effort than direct LLM integration.
- Additional backend integration components.
- External LLM calls introduce latency.
- External providers may introduce usage costs.
- AI responses cannot be guaranteed to be completely accurate.
- Provider-specific behavior may require additional adaptation.
- Recommendations require careful presentation to avoid confusion with authoritative architectural decisions.

### Risks and Mitigations

- **Risk:** The LLM generates architectural facts that do not exist in Cognigraph.

  **Mitigation:** Ground responses in retrieved architecture information. Require references to relevant entities and relationships. Clearly communicate when information is insufficient.

- **Risk:** The LLM produces an incorrect dependency or impact analysis.

  **Mitigation:** Perform authoritative dependency traversal and impact calculations through backend application services. Use the LLM only to interpret and explain the results.

- **Risk:** AI-generated recommendations are mistaken for approved architectural decisions.

  **Mitigation:** Clearly distinguish recommendations from retrieved facts and calculated results. Require human evaluation and approval before any recommendation becomes an actual architecture decision.

- **Risk:** Sensitive architecture information is exposed to external LLM providers.

  **Mitigation:** Keep provider communication in the backend, minimize transmitted information and document data-sharing implications. Provide a mechanism to disable external AI integration.

- **Risk:** Prompt injection or manipulated architecture content influences AI behavior.

  **Mitigation:** Treat user input and retrieved architecture content as untrusted data. Enforce authorization and retrieval restrictions independently of LLM instructions.

- **Risk:** An external LLM provider becomes unavailable.

  **Mitigation:** Ensure core architecture management, search and impact analysis remain functional without AI capabilities.

- **Risk:** The application becomes tightly coupled to one LLM provider.

  **Mitigation:** Isolate provider-specific integration behind an internal interface.

- **Risk:** AI-generated answers contain unsupported assumptions or incomplete information.

  **Mitigation:** Require references to supporting architecture information and explicitly communicate uncertainty or missing information.

## 6. References

- Product Vision: `../../01-product/product-vision.md`
- Problem Statement: `../../01-product/problem-statement.md`
- Architecture Principles: `../architecture-principles.md`
- Functional Requirements: `../../03-requirements/functional-requirements.md`
- Non-Functional Requirements: `../../03-requirements/non-functional-requirements.md`
- ADR-001: Architecture Style
- ADR-002: Architecture Data Strategy
- ADR-005: Technology Stack