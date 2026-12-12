# ADR-004: Single-Tenant Deployment Model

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

The initial implementation focuses on a single fictional
organizational architecture landscape.

Several deployment models could be considered:

- Single-tenant deployment.
- Shared multi-tenant deployment.
- Dedicated infrastructure per organization.

Multi-tenancy introduces additional architectural
and implementation complexity, including tenant
identification, tenant provisioning, data isolation,
tenant-specific authorization and configuration management.

These capabilities do not contribute directly to the
primary objectives of the initial Cognigraph implementation.

The project should prioritize its core capabilities:

- Enterprise architecture information management.
- Graph-based dependency modeling.
- Architecture visualization.
- Dependency and impact analysis.
- Explainable analysis results.
- Optional AI-assisted architecture exploration.

A deployment model must therefore be selected that
supports these objectives without introducing unnecessary
infrastructure and operational complexity.

## 2. Decision Drivers

- Keep the architecture and implementation focused on the
  primary objectives of the reference implementation.
- Avoid unnecessary multi-tenancy and tenant isolation complexity.
- Support reproducible local development and demonstration.
- Support containerized self-hosted deployment.
- Maintain appropriate authentication and authorization.
- Keep the domain model independent of deployment-specific
  tenant concepts.
- Avoid premature infrastructure and operational complexity.

## 3. Considered Options

### Option 1: Single-Tenant Deployment

Each Cognigraph deployment represents exactly one
organizational architecture landscape.

**Advantages:**

- Simple application and persistence architecture.
- No tenant identification or provisioning required.
- No tenant isolation mechanisms required.
- Straightforward authorization model.
- Easier local development and deployment.
- Appropriate for the project's demonstration objectives.

**Disadvantages:**

- Multiple organizations cannot share one deployment.
- Separate organizational landscapes require separate deployments.
- No centralized multi-tenant administration.

### Option 2: Shared Multi-Tenant Deployment

Multiple organizations share the same application
infrastructure, with logical data isolation.

**Advantages:**

- Shared infrastructure.
- Centralized application management.
- Potentially lower operational costs at scale.
- Multiple organizations can use the same deployment.

**Disadvantages:**

- More complex authorization and access control.
- Tenant isolation requirements across application
  and persistence layers.
- Additional domain and infrastructure complexity.
- More demanding security testing.
- Tenant provisioning and lifecycle management required.

### Option 3: Dedicated Infrastructure Per Organization

Each organization receives a separate application
deployment and infrastructure environment.

**Advantages:**

- Strong infrastructure separation.
- Independent deployment and configuration.
- Clear organizational boundaries.

**Disadvantages:**

- Higher operational complexity.
- More infrastructure management.
- Additional deployment and maintenance effort.
- Unnecessary for the initial demonstration system.

## 4. Decision

Cognigraph will use a single-tenant deployment model.

Each deployment represents exactly one organizational
architecture landscape.

The application will not implement tenant management
or tenant isolation mechanisms.

The following constraints apply:

- One organizational architecture landscape per deployment.
- No tenant provisioning functionality.
- No tenant-specific configuration management.
- No cross-tenant access control.
- No tenant identification in the domain model.
- No tenant isolation mechanisms in the persistence layer.

User authentication and role-based authorization remain
supported.

Users may have different permissions within the
single organizational architecture landscape.

The application shall support containerized deployment
and local self-hosted execution.

Kubernetes deployment may be introduced to demonstrate
cloud-native operational practices, but is not mandatory
for the initial implementation.

Option 1 was selected because it provides sufficient
deployment capabilities for the reference implementation
while minimizing unnecessary architectural complexity.

## 5. Consequences

### Positive Consequences

- Reduced implementation complexity.
- Simpler authorization and persistence models.
- No tenant provisioning requirements.
- Easier local development and deployment.
- More development capacity for core architecture features.
- Clearer initial domain model.
- Reproducible demonstration environments.

### Negative Consequences

- Multiple organizations cannot share one deployment.
- Separate organizational landscapes require separate
  deployments.
- Tenant-specific configuration and administration
  are not supported.
- The application cannot be presented as a multi-tenant
  SaaS platform.

### Risks and Mitigations

- **Risk:** The single-tenant model may limit future
  product evolution.

  **Mitigation:** Keep the domain model independent of
  deployment-specific tenant concepts. Reconsider the
  deployment model only if multi-organization support
  becomes an actual product requirement.

- **Risk:** Users may mistake the reference implementation
  for a production-ready enterprise SaaS platform.

  **Mitigation:** Clearly document the single-tenant
  deployment scope and limitations.

- **Risk:** Separate deployments may introduce operational
  overhead if multiple organizations need to be demonstrated.

  **Mitigation:** Provide reproducible containerized
  deployment instructions.

## 6. References

- Product Vision: `../../01-product/product-vision.md`
- Architecture Principles: `../architecture-principles.md`
- Functional Requirements: `../../03-requirements/functional-requirements.md`
- Non-Functional Requirements: `../../03-requirements/non-functional-requirements.md`
- Architecture Decisions Index: `README.md`