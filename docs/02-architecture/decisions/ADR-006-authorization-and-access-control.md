# ADR-006: Authorization and Access Control Model

**Status:** Accepted
**Date:** 2026-12-12
**Decision Owners:** Cognigraph Project Owner

## 1. Context

Cognigraph requires a clearly defined authorization model covering user
responsibilities, architecture management and platform administration.

The approved requirements establish:

- FR-038–FR-041 for access management.
- NFR-007 for secure authentication.
- NFR-008 for server-side authorization enforcement.
- NFR-009 for least privilege.
- NFR-038 for a single organizational architecture landscape per deployment.

ADR-005 establishes application-managed authentication. Authentication and
authorization are separate concerns: authentication establishes the user's
identity, while authorization determines the operations the authenticated
user may perform.

Cognigraph has a small number of stable responsibility categories. The
initial implementation requires a simple permission model that can be
enforced consistently for architecture information and administrative
operations.

## 2. Decision Drivers

- Define clear responsibilities for architecture and platform management.
- Apply least privilege to each role.
- Enforce authorization on the server for every protected operation.
- Keep the initial access model understandable and maintainable.
- Support one organizational architecture landscape per deployment.
- Avoid unnecessary role and policy infrastructure.
- Keep authentication separate from authorization behavior.
- Provide auditable security-relevant operations.

## 3. Considered Options

### Option 1: Role-Based Access Control

Users receive one predefined role. Each role grants a fixed set of
permissions.

**Advantages:**

- Directly represents the initial user responsibilities.
- Simple for users and administrators to understand.
- Straightforward to enforce for protected backend operations.
- Requires no complex policy engine.
- Supports automated authorization testing.

**Disadvantages:**

- Does not support fine-grained resource-specific permissions.
- Future role combinations may require additional roles or policy mechanisms.
- Organization-specific permission variations are not supported initially.

### Option 2: Attribute-Based Access Control

Authorization decisions are evaluated from attributes associated with users,
resources and the requested operation.

**Advantages:**

- Supports complex, context-dependent authorization rules.
- Can express resource-level and organizational permissions.

**Disadvantages:**

- Introduces substantially more policy infrastructure and complexity.
- Requires attribute definitions and policy evaluation semantics.
- More than the approved initial requirements justify.

### Option 3: Permission-Based Authorization Without Predefined Roles

Administrators assign individual permissions directly to users.

**Advantages:**

- Fine-grained control over individual operations.
- Avoids predefined role boundaries.

**Disadvantages:**

- Permissions must be managed individually.
- Direct assignments can become difficult to audit and understand.
- Requires additional role-equivalence or permission-management behavior.
- Does not clearly represent the documented responsibility model.

## 4. Decision

Cognigraph will use Role-Based Access Control (RBAC) for the initial
implementation.

The system shall define exactly four predefined roles:

1. Administrator
2. Enterprise Architect
3. Architect
4. Viewer

Each user shall have exactly one role. Custom roles and multiple role
assignments are outside the initial scope.

The initial implementation shall support one organizational architecture
landscape. Resource-level permissions, custom roles and tenant-specific
authorization are outside the initial scope.

## 5. Role Definitions

### Administrator

Manages users, role assignments and system configuration.

The Administrator role is intentionally separated from architecture
management responsibilities.

### Enterprise Architect

Owns architecture governance and architecture management.

This role has the broadest architecture-management permissions, including
approval of architecture changes.

### Architect

Performs day-to-day architecture management.

This role may create, edit, relate and import architecture information but
may not delete architecture components or approve architecture changes.

### Viewer

Has read-only access to architecture information and architecture change
history.

## 6. Permission Matrix

| Permission | Administrator | Enterprise Architect | Architect | Viewer |
|---|---|---|---|---|
| View architecture | No | Yes | Yes | Yes |
| Create components | No | Yes | Yes | No |
| Edit components | No | Yes | Yes | No |
| Delete components | No | Yes | No | No |
| Manage relationships | No | Yes | Yes | No |
| Import architecture data | No | Yes | Yes | No |
| Approve architecture changes | No | Yes | No | No |
| View change history | No | Yes | Yes | Yes |
| Manage users | Yes | No | No | No |
| Assign roles | Yes | No | No | No |
| Manage system configuration | Yes | No | No | No |

Permissions are role-wide within the single organizational architecture
landscape. The matrix does not define resource-level permissions.

## 7. Consequences

### Positive Consequences

- User responsibilities are represented by a small, fixed role model.
- Least privilege can be applied through the permission matrix.
- Authorization behavior is understandable and auditable.
- Server-side authorization can be tested for every protected operation.
- The initial implementation avoids custom policy and role infrastructure.
- Authentication remains independent of role assignment and authorization.

### Negative Consequences

- Individual users cannot receive multiple roles.
- Custom roles cannot represent organization-specific responsibilities.
- Resource-level permissions are unavailable.
- Enterprise-specific authorization models require a future decision.
- Changes to responsibilities require review of the predefined role matrix.

### Risks and Mitigations

- **Risk:** Frontend controls are treated as security enforcement.

  **Mitigation:** Enforce the permission matrix in backend application
  services and protected endpoints. Frontend controls may hide or disable
  actions but are not authoritative.

- **Risk:** A role receives broader permissions than intended.

  **Mitigation:** Maintain the matrix as an explicit authorization
  baseline and verify permissions through automated authorization tests.

- **Risk:** Administrative and architecture responsibilities become mixed.

  **Mitigation:** The Administrator role must not receive architecture
  management permissions under the initial matrix.

- **Risk:** Security-relevant actions are not attributable.

  **Mitigation:** Record administrative and authorization-sensitive
  operations as auditable events where required by the approved requirements.

## 8. Security Considerations

- Authorization shall be enforced on the server for every protected
  operation.
- Frontend visibility controls shall not be treated as security enforcement.
- Each user shall have exactly one role.
- Roles shall grant only the permissions listed in the permission matrix.
- Authentication and authorization shall remain conceptually separate.
- Security-relevant operations should be auditable.
- The initial implementation shall not introduce external identity providers.
- The initial implementation shall not introduce multi-tenancy or
  cross-organization authorization.
- Least privilege shall be maintained when the role matrix changes.

## 9. Requirements References

- FR-038: User Authentication
- FR-039: Role-Based Access Control
- FR-040: Authorization Enforcement
- FR-041: User Management
- NFR-007: Secure Authentication
- NFR-008: Authorization Enforcement
- NFR-009: Least Privilege
- NFR-038: Data Isolation

## 10. Related Architecture Decisions

- ADR-001: Modular Monolith Architecture
- ADR-004: Single-Tenant Deployment Model
- ADR-005: Technology Stack