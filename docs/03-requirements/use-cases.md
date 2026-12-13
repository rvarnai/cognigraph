# Cognigraph — Use Cases

**Version:** 1.0
**Status:** Approved
**Project:** Cognigraph

## 1. Introduction

### 1.1 Purpose

This document describes the primary use cases of Cognigraph.

It defines how users interact with the platform to manage,
explore, analyze and govern enterprise architecture information.

The use cases translate the approved functional requirements
into concrete interactions between actors and the system.

They provide a functional foundation for:

- Domain modeling.
- Architecture design.
- Application development.
- Functional testing.
- Validation of business requirements.

### 1.2 Scope

The use cases cover the initial functional scope of Cognigraph,
including:

- Architecture landscape management.
- Architecture component management.
- Architecture relationship management.
- Dependency exploration.
- Impact analysis.
- Architecture information search.
- Organizational ownership.
- Business capability management.
- Technology lifecycle assessment.
- AI-assisted architecture queries.
- Architecture governance and change history.

The document focuses on externally observable system behavior
and does not prescribe specific technical implementations.

### 1.3 Intended Audience

This document is intended for:

- Product owners.
- Enterprise Architects.
- Software architects and developers.
- Contributors to the Cognigraph project.

### 1.4 Use Case Priorities

The following priority levels are used:

| Priority | Description |
|---|---|
| Must | Essential capability for the initial demonstration. |
| Should | Valuable capability that should be implemented when feasible. |
| Could | Optional capability that may be considered for future iterations. |

### 1.5 Use Case Structure

Each use case describes:

- Primary and secondary actors.
- Goal.
- Preconditions.
- Trigger.
- Main success scenario.
- Alternative flows.
- Exception flows.
- Postconditions.
- Related requirements.

Domain rules and additional constraints are documented
where they are relevant to individual use cases.

### 1.6 Scope Limitations

Cognigraph is initially developed as a single-tenant
open-source reference implementation.

The initial use cases focus on demonstrating enterprise
architecture management, dependency analysis and
architecture intelligence.

Advanced enterprise integrations, extensive governance
workflows and multi-tenant capabilities are outside
the initial implementation scope.

## 2. Actors

This section identifies the actors that interact with
Cognigraph or participate in its use cases.

### 2.1 Human Actors

| Actor | Description |
|---|---|
| Platform Administrator | Manages user accounts, application roles and platform configuration. |
| Enterprise Architect | Maintains the architecture landscape, relationships and governance information. |
| Application Owner | Provides and maintains information about applications under their responsibility. |
| Component Owner | Provides and maintains information about technical architecture components. |
| Business Stakeholder | Explores architecture information and evaluates business impact. |

### 2.2 External System Actors

| Actor | Description |
|---|---|
| AI Service Provider | External system providing large language model capabilities through an integration interface. |

### 2.3 Actor Responsibilities

**Platform Administrator**

- Manages user accounts.
- Assigns application roles.
- Maintains platform-level configuration.

**Enterprise Architect**

- Creates and maintains architecture information.
- Defines relationships between architecture elements.
- Explores dependencies.
- Performs impact analysis.
- Maintains architecture governance information.

**Application Owner**

- Maintains application information.
- Provides application lifecycle information.
- Supports architecture information accuracy.

**Component Owner**

- Maintains information about assigned technical components.
- Provides technical and lifecycle information.
- Supports architecture information accuracy.

**Business Stakeholder**

- Explores architecture information.
- Understands dependencies and potential business impact.
- Uses architecture information to support decisions.

**AI Service Provider**

- Processes requests submitted through the AI integration.
- Returns generated responses.
- Does not act as an authoritative source of architecture information.

### 2.4 Actor and Authorization Considerations

The actors describe functional responsibilities and do not
necessarily represent separate technical authorization roles.

The initial implementation will use a simplified
application role model.

Detailed authorization rules will be defined separately
where required by functional and security requirements.

## 3. Use Case Catalogue

This section provides an overview of the use cases
within the initial Cognigraph scope.

The use cases are grouped by functional area.

### 3.1 Architecture Management

| ID | Use Case | Primary Actor | Priority | Status |
|---|---|---|---|---|
| UC-001 | Manage Applications | Enterprise Architect | Must | Approved |
| UC-002 | Manage Architecture Components | Enterprise Architect | Must | Approved |
| UC-003 | Define Architecture Relationships | Enterprise Architect | Must | Approved |

### 3.2 Architecture Exploration

| ID | Use Case | Primary Actor | Priority | Status |
|---|---|---|---|---|
| UC-004 | Explore Application Dependencies | Enterprise Architect | Must | Approved |
| UC-006 | Search Architecture Information | Enterprise Architect | Must | Approved |

### 3.3 Architecture Analysis

| ID | Use Case | Primary Actor | Priority | Status |
|---|---|---|---|---|
| UC-005 | Perform Impact Analysis | Enterprise Architect | Must | Approved |
| UC-009 | Assess Technology Lifecycle Risks | Enterprise Architect | Should | Approved |

### 3.4 Organizational Architecture

| ID | Use Case | Primary Actor | Priority | Status |
|---|---|---|---|---|
| UC-007 | Manage Teams and Ownership | Enterprise Architect | Should | Approved |
| UC-008 | Manage Business Capabilities | Enterprise Architect | Should | Approved |

### 3.5 AI-Assisted Architecture Intelligence

| ID | Use Case | Primary Actor | Priority | Status |
|---|---|---|---|---|
| UC-010 | Ask Natural-Language Architecture Questions | Enterprise Architect | Should | Approved |
| UC-011 | Generate Architecture Recommendations | Enterprise Architect | Could | Approved |

### 3.6 Architecture Governance

| ID | Use Case | Primary Actor | Priority | Status |
|---|---|---|---|---|
| UC-012 | Review Architecture Change History | Enterprise Architect | Should | Approved |

### 3.7 Data Import and Integration

| ID | Use Case | Primary Actor | Priority | Status |
|---|---|---|---|---|
| UC-013 | Import Architecture Data | Enterprise Architect | Should | Approved |

### 3.7 Use Case Approval

Use cases are reviewed and approved individually.

Approval confirms that the described functional behavior
and associated domain rules are agreed upon.

Approval does not imply that the functionality has
already been implemented.

## 4. Architecture Management

## UC-001: Manage Applications

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner
**Priority:** Must

### Goal

Create, maintain and retire application records within the
Cognigraph architecture landscape.

### Preconditions

- The user is authenticated.
- The user has permission to manage architecture information.

### Trigger

The Enterprise Architect wants to add a new application,
update existing application information or change its lifecycle status.

### Main Success Scenario

1. The Enterprise Architect opens the application management area.
2. The system displays the existing applications.
3. The Enterprise Architect selects the option to create
   a new application.
4. The system presents the application information form.
5. The Enterprise Architect enters the application details,
   including its unique identifier, name and description.
6. The Enterprise Architect assigns a primary owning team.
7. The Enterprise Architect optionally assigns supporting teams.
8. The Enterprise Architect selects an initial lifecycle status.
9. The Enterprise Architect submits the information.
10. The system validates the submitted information.
11. The system creates the application record.
12. The system confirms successful creation.

### Alternative Flows

- A1: The Enterprise Architect selects an existing application
  and updates its descriptive information.
- A2: The Enterprise Architect changes the lifecycle status
  of an existing application.
- A3: The Enterprise Architect changes the primary owning team.
- A4: The Enterprise Architect adds or removes supporting teams.

### Exception Flows

- E1: Required information is missing. The system identifies
  the missing fields and requests correction.
- E2: An application with an existing identifier is submitted.
  The system rejects the creation.
- E3: The user does not have permission to perform the requested
  operation.
- E4: The selected primary owning team does not exist or is
  unavailable.

### Postconditions

**Success:**

- The application record is created or updated.
- The application identifier remains unique and immutable.
- Exactly one primary owning team is assigned.
- Supporting team assignments are maintained where applicable.
- The application lifecycle status is persisted.

**Failure:**

- No unintended changes are made to the application record.

### Related Requirements

- To be mapped to approved functional requirements.


### UC-002: Manage Architecture Components

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner, Component Owner
**Priority:** Must
**Status:** Approved

#### Goal

Create, maintain and retire technical architecture
components within the Cognigraph architecture landscape.

#### Preconditions

- The user is authenticated.
- The user has permission to manage architecture information.

#### Trigger

The Enterprise Architect wants to register a new architecture
component, update existing component information or change
its lifecycle status.

#### Main Success Scenario

1. The Enterprise Architect opens the architecture component
   management area.
2. The system displays the existing architecture components.
3. The Enterprise Architect selects the option to create
   a new component.
4. The system presents the component information form.
5. The Enterprise Architect enters the component details,
   including its unique identifier, name, description
   and component type.
6. The Enterprise Architect assigns a primary responsible team.
7. The Enterprise Architect optionally assigns supporting teams.
8. The Enterprise Architect optionally provides technology
   information and documentation references.
9. The Enterprise Architect submits the information.
10. The system validates the submitted information.
11. The system creates the architecture component record.
12. The system confirms successful creation.

#### Alternative Flows

- A1: The Enterprise Architect selects an existing component and updates its descriptive information.
- A2: The Enterprise Architect changes the lifecycle status of an existing component.
- A3: The Enterprise Architect changes the primary responsible team.
- A4: The Enterprise Architect adds or removes supporting teams.
- A5: The Enterprise Architect updates the technology information or documentation references.

#### Exception Flows

- E1: Required information is missing. The system identifies
  the missing fields and requests correction.
- E2: A component with an existing identifier is submitted.
  The system rejects the creation.
- E3: The user does not have permission to perform the
  requested operation.
- E4: The selected owning team does not exist or is unavailable.
- E5: An invalid component type or lifecycle status is submitted.
  The system rejects the operation.

#### Postconditions

**Success:**

- The component record is created or updated.
- The component identifier remains unique and immutable.
- Exactly one primary responsible team is assigned.
- Supporting team assignments are maintained where applicable.
- The component type is recorded.
- The lifecycle status is persisted.
- Optional technology and documentation information
  is maintained.

**Failure:**

- No unintended changes are made to the component record.

#### Domain Rules

- Every architecture component has a unique and immutable
  identifier.
- Every architecture component has exactly one responsible
  owning team.
- A component may be associated with multiple applications.
- Components use the same lifecycle states as applications:
  - Planned
  - Active
  - Under Maintenance
  - Retired
  - Decommissioned
- Component types are controlled and explicitly defined.
- Application association does not imply ownership
  of a component.

#### Initial Component Types

| Component Type | Description |
|---|---|
| Application | An application providing business or technical functionality. |
| Service | A technical service providing specific functionality. |
| Database | A data storage system. |
| Interface | An integration endpoint or communication interface. |
| Infrastructure Resource | A technical infrastructure resource supporting applications or services. |

#### Related Requirements

- To be mapped to approved functional requirements.


### UC-003: Define Architecture Relationships

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner, Component Owner
**Priority:** Must
**Status:** Approved

#### Goal

Define, maintain and remove meaningful relationships between
architecture elements within the Cognigraph architecture landscape.

These relationships provide the foundation for architecture
exploration, dependency analysis and impact assessment.

#### Preconditions

- The user is authenticated.
- The user has permission to manage architecture information.
- The source and target architecture elements exist.

#### Trigger

The Enterprise Architect wants to establish, update or remove
a relationship between two architecture elements.

#### Main Success Scenario

1. The Enterprise Architect opens the architecture relationship
   management area.
2. The system displays existing architecture relationships.
3. The Enterprise Architect selects the option to create
   a new relationship.
4. The system presents the relationship definition form.
5. The Enterprise Architect selects the source architecture element.
6. The Enterprise Architect selects the relationship type.
7. The Enterprise Architect selects the target architecture element.
8. The Enterprise Architect optionally provides a description,
   criticality information and supporting documentation.
9. The Enterprise Architect submits the relationship.
10. The system validates the selected elements and relationship type.
11. The system checks whether the relationship is permitted
    between the selected element types.
12. The system checks for an existing duplicate relationship.
13. The system creates the relationship.
14. The system confirms successful creation.

#### Alternative Flows

- A1: The Enterprise Architect selects an existing relationship
  and updates its descriptive information.

- A2: The Enterprise Architect changes the relationship type
  or its source or target, subject to relationship validation.

- A3: The Enterprise Architect removes an existing relationship.
  The system requests confirmation before removal.

- A4: The Enterprise Architect explores existing relationships
  of an architecture element.

#### Exception Flows

- E1: The selected source or target element does not exist.
  The system rejects the operation.

- E2: The selected relationship type is not permitted
  between the selected element types.
  The system explains the validation failure.

- E3: An equivalent relationship already exists.
  The system rejects the duplicate.

- E4: The user does not have permission to perform
  the requested operation.

- E5: Required information is missing.
  The system identifies the missing information
  and requests correction.

#### Postconditions

**Success:**

- The relationship is created, updated or removed.
- Every persisted relationship references existing
  architecture elements.
- The relationship type and direction are explicitly defined.
- The architecture landscape reflects the resulting
  relationship information.
- The relationship information is available for
  architecture exploration and analysis.

**Failure:**

- No unintended changes are made to existing relationships.
- The architecture landscape remains consistent.

#### Domain Rules

- Every relationship connects exactly two architecture elements.
- Every relationship has a defined source and target.
- Relationship types are controlled and explicitly defined.
- The relationship type catalogue is extensible by Cognigraph.
- Users cannot introduce arbitrary relationship types.
- Relationship direction has a defined semantic meaning.
- Relationship types must be compatible with the selected
  source and target element types.
- Duplicate relationships of the same type between
  the same elements are not permitted.
- Reverse dependencies can be derived by traversing
  relationships in the opposite direction.
- Reciprocal relationships are not created automatically.
- Ownership information is managed through the corresponding
  application, component and team management capabilities.
- Relationships must not reference non-existing architecture elements.
- Relationship criticality is optional.
- Relationships do not have independent lifecycle states
  in the initial scope.

#### Relationship Criticality

The following criticality levels are supported:

| Criticality | Description |
|---|---|
| Low | Limited impact if the relationship is unavailable. |
| Medium | Noticeable operational or functional impact. |
| High | Significant business or technical impact. |
| Critical | Essential dependency; failure can cause major business disruption. |

Criticality is optional and should only be assigned
when meaningful for the relationship.

#### Initial Relationship Types

| Relationship Type | Description |
|---|---|
| Depends On | One architecture element depends on another. |
| Uses | One architecture element uses another element. |
| Calls | One service or application invokes another service or interface. |
| Accesses | One architecture element accesses a database or data resource. |
| Exposes | An application exposes an interface through which other applications or services can interact with it. |
| Runs On | A technical component is deployed on an infrastructure component. |
| Implements | An application or service implements a business capability. |
| Supports | An architecture element supports a business capability. |

The permitted combinations of source and target element types
will be explicitly defined.

#### Related Requirements

- To be mapped to approved functional requirements.

## 5. Architecture Exploration

### UC-004: Explore Application Dependencies

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner, Business Stakeholder
**Priority:** Must
**Status:** Approved

#### Goal

Explore and understand direct and indirect dependencies
between applications and other architecture elements.

The use case enables users to navigate the architecture
landscape and understand how applications are connected
through technical and organizational relationships.

#### Preconditions

- The user is authenticated.
- The user has permission to view architecture information.
- The selected application exists.
- Architecture relationships have been defined where applicable.

#### Trigger

The Enterprise Architect wants to understand the dependencies
of an application or identify other architecture elements
that depend on it.

#### Main Success Scenario

1. The Enterprise Architect opens the application landscape.
2. The system displays the available applications.
3. The Enterprise Architect selects an application.
4. The system displays the application details.
5. The Enterprise Architect selects the dependency exploration
   function.
6. The system retrieves the directly connected architecture elements
   relevant to dependency exploration.
7. The system displays the selected application and its
   direct dependencies.
8. The Enterprise Architect selects a dependency to explore
   its own relationships.
9. The system displays the additional connected elements.
10. The Enterprise Architect navigates through the architecture
    landscape.
11. The system displays relationship types, directions
    and available criticality information.
12. The Enterprise Architect completes the exploration.

#### Alternative Flows

- A1: The Enterprise Architect selects reverse dependency
  exploration. The system displays architecture elements
  that depend on the selected application.

- A2: The Enterprise Architect requests indirect dependencies.
  The system explores relationships across multiple steps.

- A3: The Enterprise Architect applies filters to restrict
  the displayed elements by component type or relationship type.

- A4: The Enterprise Architect changes the maximum dependency
  exploration depth.

- A5: The Enterprise Architect selects an architecture element
  in the visualization. The system displays its details
  and available navigation options.

- A6: The Enterprise Architect switches between graph
  visualization and structured list or table representation.

#### Exception Flows

- E1: The selected application does not exist.
  The system informs the user.

- E2: No relationships are defined for the selected application.
  The system displays the application without dependencies.

- E3: No matching relationships exist for the selected filters.
  The system displays an appropriate empty state.

- E4: The dependency exploration cannot be completed.
  The system informs the user and preserves the current context.

#### Postconditions

**Success:**

- The requested dependency information is displayed.
- Direct and indirect dependencies are distinguishable.
- Relationship types and directions are visible.
- The user can navigate between connected architecture elements.
- Circular dependencies are identified when detected.
- The user can inspect dependencies using graph or
  structured list/table representations.

**Failure:**

- No architecture information is modified.
- The existing architecture landscape remains unchanged.

#### Domain Rules

- Dependency exploration uses the relationships defined
  through UC-003.
- Forward and reverse dependency exploration are supported.
- Indirect dependencies are derived through relationship traversal.
- Only relationship types designated as relevant for dependency
  analysis are included in dependency traversal.
- Relationship direction must be respected during traversal.
- Relationship criticality is displayed when available.
- Circular dependencies must be detected and identified.
- Circular dependencies are not automatically prohibited.
- The exploration depth is configurable.
- The default exploration depth is three relationship steps.
- Unlimited exploration may be requested.
- Filters must not modify the underlying architecture model.
- The same architecture element must not be repeatedly expanded
  within the same exploration path.
- The visualization must distinguish between different
  relationship types.

#### Dependency Exploration Settings

| Setting | Description | Default |
|---|---|---|
| Exploration Direction | Forward or reverse dependency traversal | Forward |
| Maximum Depth | Maximum number of relationship steps | 3 |
| Relationship Types | Relationship types included in traversal | Dependency-relevant types |
| Component Types | Optional filter for displayed architecture elements | All |
| Visualization | Graph or structured list/table representation | Graph |

#### Relationship Traversal

Not every architecture relationship represents a dependency.

The following initial relationship semantics are relevant
to dependency exploration:

| Relationship Type | Included in Dependency Traversal | Description |
|---|---|---|
| Depends On | Yes | Explicit dependency between architecture elements. |
| Uses | Yes | Functional or technical usage dependency. |
| Calls | Yes | Invocation dependency between services or applications. |
| Accesses | Yes | Dependency on a database or data resource. |
| Runs On | No | Deployment relationship. |
| Implements | No | Business capability realization. |
| Supports | No | Business alignment relationship. |

The relationship catalogue may be extended as additional
dependency semantics are introduced.

#### Circular Dependencies

Cognigraph must identify circular dependencies during
dependency exploration.

Circular dependencies are valid architecture information
and must not be automatically rejected.

The system should make circular paths distinguishable
in the visualization and avoid infinite traversal.

#### Exploration Depth

The default exploration depth is three relationship steps.

Users may select a different depth or request unlimited
exploration.

Unlimited exploration should still prevent repeated
expansion of previously visited elements within the
same traversal path.

#### Related Requirements

- To be mapped to approved functional requirements.


### UC-006: Search Architecture Information

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner, Component Owner, Business Stakeholder
**Priority:** Must
**Status:** Approved

#### Goal

Search and discover architecture information across the
Cognigraph architecture landscape.

The use case enables users to locate applications,
architecture components and other supported architecture
elements without having to navigate the architecture
landscape manually.

#### Preconditions

- The user is authenticated.
- The user has permission to view architecture information.
- Architecture information is available in Cognigraph.

#### Trigger

The user wants to find a specific architecture element
or discover architecture information matching particular
search criteria.

#### Main Success Scenario

1. The user opens the architecture search function.
2. The system presents the search interface.
3. The user enters a search term.
4. The user optionally selects filters such as element type
   or lifecycle status.
5. The user submits the search.
6. The system searches the supported architecture information.
7. The system retrieves matching architecture elements.
8. The system displays the search results grouped by
   architecture element type.
9. The user reviews the results.
10. The user selects an architecture element.
11. The system opens the corresponding architecture
    element detail view.

#### Alternative Flows

- A1: The user searches using a unique architecture
  element identifier.

- A2: The user searches using a partial name or description.

- A3: The user restricts the search to specific architecture
  element types.

- A4: The user filters results by lifecycle status.

- A5: The user filters results by technology.

- A6: The user changes the search criteria and submits
  another search.

- A7: The user selects an architecture element and navigates
  to its relationships or dependencies.

#### Exception Flows

- E1: No matching architecture elements are found.
  The system displays an appropriate empty state.

- E2: The search criteria are invalid.
  The system informs the user and requests correction.

- E3: The search operation cannot be completed.
  The system informs the user without losing the current
  search context.

#### Postconditions

**Success:**

- Matching architecture information is displayed.
- Search results can be filtered by supported criteria.
- The user can navigate to the corresponding architecture
  element details.
- The user can continue exploring architecture relationships
  and dependencies.

**Failure:**

- No architecture information is modified.
- The existing architecture landscape remains unchanged.

#### Domain Rules

- Search operates across supported architecture element types.
- Search results must respect the user's access permissions.
- Name and identifier searches support partial matching.
- Search matching is case-insensitive.
- Description search is supported where applicable.
- Results are grouped by architecture element type.
- Filters restrict the displayed search results.
- Search operations must not modify architecture information.
- Search results must reference existing architecture elements.
- Retired and decommissioned elements are included in search
  results by default.
- Lifecycle filters allow users to restrict results to
  specific lifecycle states.
- Semantic and AI-powered search are outside the scope
  of this use case.
- The search scope can be extended as additional architecture
  element types are introduced.

#### Initial Search Scope

| Element Type | Searchable Information |
|---|---|
| Applications | Identifier, name, description, lifecycle status |
| Architecture Components | Identifier, name, description, component type, lifecycle status |
| Teams | Name and description |
| Business Capabilities | Name and description |
| Relationships | Relationship type and description |

Teams and business capabilities become searchable when
their respective management capabilities are available.

#### Search Criteria

| Search Criterion | Description | Priority |
|---|---|---|
| Name | Search by full or partial element name | Must |
| Identifier | Search by full or partial unique identifier | Must |
| Description | Search descriptive information | Should |
| Element Type | Restrict results to selected element types | Must |
| Lifecycle Status | Restrict results by lifecycle status | Should |
| Technology | Search or filter by associated technology | Should |

#### Search Results

Search results should provide the following information
where applicable:

| Information | Description |
|---|---|
| Name | Human-readable element name |
| Identifier | Unique architecture element identifier |
| Element Type | Application, component, team or capability |
| Description | Short description of the element |
| Lifecycle Status | Current lifecycle status |
| Technology | Associated technology information, where applicable |

Results should be grouped by architecture element type.

#### Navigation

Selecting a search result opens the corresponding
architecture element detail view.

From the detail view, users can navigate to related
architecture elements and explore dependencies using UC-004.

#### Limitations

The initial search capability focuses on architecture
information maintained directly in Cognigraph.

Advanced full-text search, semantic search, external
search integrations and dedicated search infrastructure
are outside the initial implementation scope.

AI-powered architecture queries are covered separately
by UC-010.

#### Related Requirements

- To be mapped to approved functional requirements.

## 6. Architecture Analysis

### UC-005: Perform Impact Analysis

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner, Component Owner, Business Stakeholder
**Priority:** Must
**Status:** Approved

#### Goal

Identify and assess architecture elements that may be affected by the unavailability or planned modification of an application or technical architecture component.

The use case enables Enterprise Architects to understand potential operational and change impacts based on documented architecture relationships.

#### Preconditions

- The user is authenticated.
- The user has permission to view architecture information.
- The selected impact subject exists.
- Architecture relationships have been defined where applicable.

#### Trigger

The Enterprise Architect wants to assess the potential impact of an application or component becoming unavailable or undergoing a planned change.

#### Main Success Scenario

1. The Enterprise Architect opens the impact analysis function.
2. The system presents the available architecture elements.
3. The Enterprise Architect selects an impact subject.
4. The Enterprise Architect selects the type of impact analysis.
5. The Enterprise Architect optionally provides a description of the planned change.
6. The system retrieves the relevant architecture relationships.
7. The system identifies directly affected architecture elements.
8. The system traverses relevant relationships to identify indirectly affected elements.
9. The system determines the impact paths connecting the impact subject to the potentially affected elements.
10. The system considers available relationship criticality information.
11. The system presents the identified impact results.
12. The Enterprise Architect reviews the affected elements and their impact paths.
13. The Enterprise Architect completes the assessment.

#### Alternative Flows

- A1: The Enterprise Architect performs an operational impact analysis to identify elements potentially affected by the unavailability of the selected element.

- A2: The Enterprise Architect performs a change impact analysis to identify elements potentially affected by a planned modification.

- A3: The Enterprise Architect restricts the analysis to a specific relationship type or architecture element type.

- A4: The Enterprise Architect changes the maximum analysis depth.

- A5: The Enterprise Architect selects an affected element to inspect its details and the relationship path connecting it to the impact subject.

- A6: The Enterprise Architect switches between graphical and structured representations of the impact results.

#### Exception Flows

- E1: The selected impact subject does not exist. The system informs the user.

- E2: No relevant relationships are defined for the selected impact subject. The system displays the impact subject without identified dependencies.

- E3: No potentially affected elements are identified. The system displays an appropriate empty state.

- E4: The impact analysis cannot be completed. The system informs the user and preserves the current context.

- E5: The architecture information is insufficient to establish certain impact paths. The system indicates that the assessment may be incomplete.

#### Postconditions

**Success:**

- The impact analysis results are displayed.
- Direct and indirect impacts are distinguishable.
- Identified impact paths are available for inspection.
- Available relationship criticality information is displayed.
- The Enterprise Architect can inspect the potentially affected architecture elements.
- The optional change description is included in the assessment context when provided.

**Failure:**

- No architecture information is modified.
- The existing architecture landscape remains unchanged.

#### Domain Rules

- Impact analysis uses the architecture relationships defined through UC-003.
- Impact analysis builds upon the dependency traversal capabilities defined in UC-004.
- Operational impact analysis identifies elements potentially affected by the unavailability of the selected impact subject.
- Change impact analysis identifies elements that may require assessment following a planned change.
- The impact subject must be an application or architecture component.
- A change description is optional.
- Relationship direction must be respected during traversal.
- Only relationship types relevant to the selected analysis scenario are considered.
- Direct and indirect impacts must be distinguishable.
- The system must identify and display the relationship paths connecting affected elements to the impact subject.
- Relationship criticality must be displayed when available.
- Missing criticality information must not prevent impact analysis.
- Circular dependencies must not result in infinite traversal.
- The analysis depth is configurable.
- The default analysis depth is three relationship steps.
- The system must not present potential impacts as confirmed business consequences.
- The analysis must reflect the architecture information currently maintained in Cognigraph.
- Incomplete architecture information must be communicated to the user where identifiable.
- For impact analysis, relationship traversal must identify architecture elements that depend directly or indirectly
  on the selected impact subject.
- Traversal must respect the direction and semantics of the relationship types involved.

#### Impact Analysis Types

| Analysis Type | Description |
|---|---|
| Operational Impact | Identifies elements potentially affected by the unavailability of an architecture element. |
| Change Impact | Identifies elements potentially affected by a planned modification to an architecture element. |

#### Impact Result Information

| Information | Description |
|---|---|
| Impact Subject | Architecture element being assessed. |
| Change Description | Optional description of the planned modification. |
| Affected Element | Potentially affected architecture element. |
| Element Type | Type of the affected architecture element. |
| Impact Direction | Direct or indirect impact. |
| Impact Path | Relationship path connecting the impact subject and affected element. |
| Relationship Types | Relationships involved in the impact path. |
| Relationship Criticality | Available criticality information for relevant relationships. |

#### Analysis Depth

The default analysis depth is three relationship steps.

The Enterprise Architect may select a different depth or request unlimited analysis.

Unlimited analysis must still prevent repeated traversal of previously visited elements.

#### Limitations

Impact analysis results represent potential impacts derived from documented architecture relationships.

The accuracy and completeness of the results depend on the quality and completeness of the architecture information maintained in Cognigraph.

Cognigraph does not automatically establish actual business consequences or guarantee that all real-world dependencies have been documented.

#### Related Requirements

- To be mapped to approved functional requirements.


### UC-009: Assess Technology Lifecycle Risks

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner, Component Owner
**Priority:** Should
**Status:** Approved

#### Goal

Identify and assess potential technology lifecycle risks across the Cognigraph architecture landscape.

The use case enables Enterprise Architects to identify applications and architecture components using outdated, unsupported or soon-to-be unsupported technology versions.

#### Preconditions

- The user is authenticated.
- The user has permission to view architecture information.
- Applications or architecture components exist where technology associations are required.
- Technology lifecycle information is available where lifecycle assessments are required.

#### Trigger

The Enterprise Architect wants to review the technology lifecycle status across the architecture landscape or investigate potential lifecycle risks associated with a specific technology version.

#### Main Success Scenario

1. The Enterprise Architect opens the technology lifecycle assessment function.
2. The system displays the technology catalogue and available lifecycle information.
3. The Enterprise Architect selects a technology or technology version.
4. The system retrieves the associated lifecycle information.
5. The system automatically determines the current lifecycle status based on the available support dates.
6. The system identifies applications and architecture components using the selected technology version.
7. The system identifies versions that are approaching or have passed their documented support dates.
8. The system presents the lifecycle assessment results.
9. The Enterprise Architect reviews the identified findings.
10. The Enterprise Architect selects a technology version or affected architecture element to inspect its details.
11. The system displays the relevant technology information, lifecycle data and affected architecture elements.

#### Alternative Flows

- A1: The Enterprise Architect creates a new technology entry in the centralized technology catalogue and maintains its descriptive information.

- A2: The Enterprise Architect registers a technology version and records its lifecycle information.

- A3: The Enterprise Architect associates a technology version with an application or architecture component.

- A4: The Enterprise Architect updates existing technology lifecycle information.

- A5: The Enterprise Architect reviews all applications and components associated with a particular technology.

- A6: The Enterprise Architect filters lifecycle assessment results by technology, lifecycle status or architecture element type.

- A7: The Enterprise Architect reviews technologies approaching end of support within the configured threshold.

- A8: The Enterprise Architect investigates an unsupported technology version and navigates to its affected architecture elements.

- A9: The Enterprise Architect updates the lifecycle information source and verification date.

#### Exception Flows

- E1: The selected technology or version does not exist. The system informs the user.

- E2: No lifecycle information is available for a technology version. The system identifies its lifecycle status as Unknown.

- E3: No applications or architecture components use the selected technology version. The system displays an appropriate empty state.

- E4: The lifecycle information is incomplete or inconsistent. The system indicates that the assessment may be incomplete.

- E5: The lifecycle assessment cannot be completed. The system informs the user without losing the current context.

- E6: The user does not have permission to perform the requested operation.

#### Postconditions

**Success:**

- Technology lifecycle information is displayed.
- Technology versions are associated with their respective applications and architecture components.
- Potential lifecycle risks are identified.
- Affected architecture elements can be inspected.
- Lifecycle information sources and verification dates are available where recorded.
- Lifecycle statuses reflect the current support dates and configured assessment threshold.

**Failure:**

- No unintended changes are made to architecture or technology information.
- Existing technology associations remain consistent.

#### Domain Rules

- The technology catalogue is centrally maintained.
- Every technology has a unique identifier and name.
- A technology can have multiple versions.
- Technology versions are maintained as reusable catalogue entries.
- Applications and architecture components can use multiple technologies and technology versions.
- A technology version can be used by multiple applications and architecture components.
- Technology associations must reference existing technology entries and versions.
- Lifecycle information is maintained at technology-version level where applicable.
- Lifecycle information must distinguish standard support and extended support where both exist.
- Lifecycle status is calculated automatically using available support information.
- The initial lifecycle statuses are Supported, Approaching End of Support, Unsupported and Unknown.
- The approaching end-of-support threshold is configurable.
- The default approaching end-of-support threshold is 12 months.
- Missing lifecycle information must result in an Unknown status rather than an assumed support status.
- Lifecycle assessments must distinguish verified information from information that has not been verified.
- Lifecycle information must include its source and last verification date where available.
- Unsupported technology must not automatically be interpreted as a confirmed security vulnerability or critical business risk.
- The system must identify architecture elements affected by a technology lifecycle finding.
- Technology lifecycle assessments must not modify existing architecture information.
- Technology information and associations must remain available when a technology version becomes unsupported.
- Technology lifecycle information is maintained manually in the initial implementation.

#### Technology Information

| Attribute | Description |
|---|---|
| Identifier | Unique technology identifier |
| Name | Technology name |
| Description | Description of the technology |
| Vendor | Vendor or maintaining organization |
| Category | Technology category, where applicable |

#### Technology Version Information

| Attribute | Description |
|---|---|
| Technology | Associated technology |
| Version | Specific technology version |
| Release Date | Initial release date |
| End of Standard Support | End of standard support date |
| End of Extended Support | End of extended support date |
| Lifecycle Status | Automatically calculated lifecycle status |
| Information Source | Source of lifecycle information |
| Last Verified | Date when lifecycle information was last checked |

#### Technology Lifecycle Status

| Status | Description |
|---|---|
| Supported | The version is within its documented support period. |
| Approaching End of Support | The documented applicable support end date is approaching within the configured threshold. |
| Unsupported | The documented applicable support period has ended. |
| Unknown | Lifecycle information is unavailable or insufficient to determine the status. |

Where standard and extended support periods are both available, the system must distinguish between them.

The system must use the applicable support period when determining the lifecycle status and must not silently treat standard support expiration as complete loss of support when extended support is available.

#### Technology Associations

The system must support associations between technology versions and architecture elements.

Supported architecture element types:

- Applications
- Architecture Components

An architecture element can use multiple technology versions.

A technology version can be associated with multiple architecture elements.

Technology associations must follow the established architecture relationship model.

#### Lifecycle Assessment Results

The system must provide an overview of technology lifecycle findings across the architecture landscape.

The overview should include:

- Technology name and version.
- Vendor or maintaining organization, where available.
- Current lifecycle status.
- Standard and extended support dates, where available.
- Applications using the technology version.
- Architecture components using the technology version.
- Lifecycle information source.
- Last verification date.

#### Lifecycle Risk Overview

The system should allow Enterprise Architects to:

- Identify unsupported technology versions.
- Identify versions approaching end of support.
- Review technology lifecycle status across the architecture landscape.
- Identify affected applications and components.
- Navigate from a lifecycle finding to the corresponding architecture elements.

The initial implementation does not introduce an automated overall business risk score.

#### Lifecycle Information Management

Technology lifecycle information is maintained manually in the initial implementation.

The system must allow authorized users to create and update technology lifecycle information.

The lifecycle status is calculated automatically using the maintained support dates and configured assessment threshold.

The approaching end-of-support threshold must be configurable, with an initial default of 12 months.

External integrations for automatically retrieving vendor lifecycle information are outside the initial implementation scope.

#### Limitations

The initial implementation focuses on technology lifecycle information and its association with applications and architecture components.

Automated vulnerability detection, security assessments, automated technology replacement recommendations and sophisticated risk scoring are outside the initial scope.

Cognigraph does not guarantee the completeness or correctness of manually maintained vendor lifecycle information.

Technology lifecycle findings represent potential risks and require interpretation by an Enterprise Architect.

#### Related Requirements

- To be mapped to approved functional requirements.

## 7. Organizational Architecture

### UC-007: Manage Teams and Ownership

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner, Component Owner
**Priority:** Should
**Status:** Approved

#### Goal

Manage organizational teams and establish ownership
relationships between teams and architecture elements.

The use case enables Cognigraph users to identify
the organizational team accountable for an application
or technical architecture component.

#### Preconditions

- The user is authenticated.
- The user has permission to manage organizational information.
- Architecture elements exist where ownership assignments
  are required.

#### Trigger

The Enterprise Architect wants to create or maintain
a team, assign ownership of an architecture element,
or inspect the architecture portfolio of a team.

#### Main Success Scenario

1. The Enterprise Architect opens team management.
2. The system displays the registered teams.
3. The Enterprise Architect selects the option to create
   a new team.
4. The system presents the team definition form.
5. The Enterprise Architect enters the team name
   and optional descriptive information.
6. The Enterprise Architect submits the team information.
7. The system validates the information.
8. The system creates the team.
9. The system confirms successful creation.

#### Alternative Flows

- A1: The Enterprise Architect selects an existing team
  and updates its descriptive information.

- A2: The Enterprise Architect selects an application
  or architecture component and assigns an owning team.

- A3: The Enterprise Architect changes the owning team
  of an existing architecture element.

- A4: The Enterprise Architect opens a team and reviews
  its owned architecture elements.

- A5: The Enterprise Architect retires a team.
  The system prevents new ownership assignments to
  the retired team.

- A6: The Enterprise Architect searches for a team
  or its owned architecture elements.

#### Exception Flows

- E1: A team with the same unique identifier already exists.
  The system rejects the creation.

- E2: The selected architecture element does not exist.
  The system rejects the ownership assignment.

- E3: The selected team is retired.
  The system rejects new ownership assignments.

- E4: The user does not have permission to perform
  the requested operation.

- E5: Required team information is missing.
  The system identifies the missing information.

- E6: A team is retired while still owning architecture
  elements. The system requires ownership assignments
  to be resolved before permanent deletion.

#### Postconditions

**Success:**

- The team is created or updated.
- Ownership assignments are established or changed.
- The team portfolio reflects its current ownership assignments.
- Architecture element details display their owning team
  where assigned.
- Ownership assignment history is maintained.

**Failure:**

- No unintended changes are made to team or ownership information.
- Existing ownership assignments remain consistent.

#### Domain Rules

- Every team has a unique identifier and name.
- A team can own multiple applications and architecture components.
- An application or architecture component can have
  at most one primary owning team.
- Ownership assignments are optional.
- Ownership can be transferred between teams.
- Retired teams cannot receive new ownership assignments.
- Retired teams may retain historical ownership information.
- Ownership assignments must reference existing teams
  and architecture elements.
- Permanent team deletion requires existing ownership
  assignments to be resolved.
- Ownership is distinct from operational support
  and other organizational responsibilities.
- Ownership information must be available during
  architecture exploration and impact analysis.
- Ownership is conceptually represented as an architecture
  relationship but managed through dedicated ownership
  operations.
- Ownership information must not be duplicated across
  separate relationship and ownership records.

#### Team Information

| Attribute | Description |
|---|---|
| Identifier | Unique team identifier |
| Name | Team name |
| Description | Optional team description |
| Status | Active or Retired |

#### Ownership Information

| Attribute | Description |
|---|---|
| Architecture Element | Application or architecture component |
| Owning Team | Team accountable for the element |
| Assignment Date | Date when ownership was assigned |
| End Date | Date when ownership ended, if applicable |
| Description | Optional explanation of the ownership assignment |

#### Ownership History

The system must maintain basic ownership assignment history.

When ownership is transferred:

- The previous ownership assignment is retained.
- The previous assignment receives an end date.
- A new ownership assignment is created.
- The new assignment becomes the current ownership assignment.

Historical ownership information must remain available
even when a team is retired.

#### Team Portfolio

The system must provide an overview of architecture
elements owned by a selected team.

The portfolio must distinguish between:

- Applications
- Architecture Components

#### Limitations

The initial implementation supports one primary owning
team per application or architecture component.

Multiple ownership assignments, RACI models, operational
support assignments and detailed organizational hierarchies
are outside the initial scope.

Teams are maintained as a flat organizational structure
without parent-child relationships.

#### Related Requirements

- To be mapped to approved functional requirements.


### UC-008: Manage Business Capabilities

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Business Stakeholder, Application Owner
**Priority:** Should
**Status:** Approved

#### Goal

Manage business capabilities and establish relationships between business capabilities and supporting applications.

The use case enables Enterprise Architects to connect business architecture with the application landscape and understand how IT applications support business operations.

#### Preconditions

- The user is authenticated.
- The user has permission to manage architecture information.
- Applications exist where capability assignments are required.

#### Trigger

The Enterprise Architect wants to create or maintain a business capability, associate applications with a capability, or inspect the applications supporting a particular business capability.

#### Main Success Scenario

1. The Enterprise Architect opens business capability management.
2. The system displays the registered business capabilities.
3. The Enterprise Architect selects the option to create a new capability.
4. The system presents the capability definition form.
5. The Enterprise Architect enters the capability name and descriptive information.
6. The Enterprise Architect submits the capability information.
7. The system validates the information.
8. The system creates the business capability.
9. The system confirms successful creation.

#### Alternative Flows

- A1: The Enterprise Architect selects an existing capability and updates its descriptive information.

- A2: The Enterprise Architect selects a business capability and associates one or more supporting applications.

- A3: The Enterprise Architect removes an existing application-to-capability assignment.

- A4: The Enterprise Architect opens a business capability and reviews its supporting applications.

- A5: The Enterprise Architect selects an application and reviews the business capabilities it supports.

- A6: The Enterprise Architect retires a business capability. The system prevents new application assignments to the retired capability.

- A7: The Enterprise Architect searches for a business capability by name or description.

#### Exception Flows

- E1: A business capability with the same unique identifier already exists. The system rejects the creation.

- E2: The selected application does not exist. The system rejects the assignment.

- E3: The selected capability is retired. The system rejects new application assignments.

- E4: The user does not have permission to perform the requested operation.

- E5: Required capability information is missing. The system identifies the missing information.

- E6: The capability cannot be retired because the requested operation would violate existing domain constraints. The system explains the reason.

#### Postconditions

**Success:**

- The business capability is created or updated.
- Application-to-capability relationships are established or removed.
- The capability overview reflects its current supporting applications.
- Application details display their associated business capabilities.
- Retired capabilities remain available for historical reference.
- Existing application-to-capability relationships are preserved when a capability is retired.

**Failure:**

- No unintended changes are made to business capability information.
- Existing application-to-capability relationships remain consistent.

#### Domain Rules

- Every business capability has a unique identifier and name.
- Every business capability has a descriptive definition.
- Business capabilities are independent domain entities, not Architecture Components or Applications.
- Business capabilities support an optional parent-child hierarchy with a maximum depth of three levels.
- Top-level business capabilities have no parent.
- A business capability can have multiple child capabilities.
- The system prevents circular parent-child relationships.
- The system prevents hierarchy changes that would exceed the maximum permitted depth.
- A business capability can be supported by multiple applications.
- An application can support multiple business capabilities.
- Capability-to-application relationships use the controlled relationship catalogue established in UC-003.
- The relationship type `Supports` expresses that an application supports a business capability.
- Relationship direction must be consistent: the application is the source and the business capability is the target.
- Retired capabilities cannot receive new application assignments.
- Existing capability information remains available after retirement.
- Existing application-to-capability relationships are preserved when a capability is retired.
- Removing an application assignment must not delete the application or the business capability.
- Business capabilities are independent of organizational teams.
- Business capabilities do not require individual ownership assignments in the initial scope.
- Capability management must not duplicate application information.
- Technical components are not directly associated with business capabilities in the initial scope. Their relevance can be derived through application dependencies.
- Every application has exactly one primary owning team. Supporting team assignments are optional and are managed through the Ownership domain concept.

#### Business Capability Information

| Attribute | Description |
|---|---|
| Identifier | Unique business capability identifier |
| Name | Business capability name |
| Description | Definition and purpose of the capability |
| Status | Active or Retired |

#### Capability-to-Application Relationships

| Attribute | Description |
|---|---|
| Business Capability | The business capability being supported |
| Application | The application supporting the capability |
| Relationship Type | Supports |
| Description | Optional explanation of the relationship |

#### Capability Overview

The system must provide an overview of the applications supporting a selected business capability.

The overview should display:

- Business capability name and description.
- Current lifecycle status.
- Parent capability, where applicable.
- Child capabilities, where applicable.
- Associated applications.
- Available application descriptions.
- Relevant application ownership information, including the primary owning team and supporting teams where available.

#### Application Overview

The system must provide an overview of the business capabilities supported by a selected application.

This information should be accessible from the application detail view.

#### Lifecycle Management

Business capabilities support the following initial lifecycle states:

- Active
- Retired

Retirement does not delete the capability or its historical information.

Existing relationships must remain available for historical reference.

Retired capabilities cannot receive new application assignments.

#### Limitations

The initial implementation supports a bounded business capability hierarchy with a maximum depth of three levels.

Each capability can have multiple child capabilities and can be associated with multiple applications. Each application can support multiple capabilities.

Circular parent-child relationships and hierarchy changes exceeding the maximum permitted depth are prohibited.

Direct associations between technical components and business capabilities are outside the initial scope.

Advanced business architecture modelling, capability maturity assessments and business capability heatmaps are also outside the initial scope.

Individual business capability ownership assignments are outside the initial scope.

#### Related Requirements

- [FR-045: Business Capability Management](functional-requirements.md#fr-045-business-capability-management)

## 8. AI-Assisted Architecture Intelligence

### UC-010: Ask Natural-Language Architecture Questions

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner, Component Owner, Business Stakeholder
**Priority:** Should
**Status:** Approved

#### Goal

Enable users to ask questions about the Cognigraph architecture landscape using natural language and receive answers grounded in documented architecture information.

The use case provides an AI-assisted interface for exploring architecture information, understanding dependencies and relationships, investigating potential impacts and retrieving technology lifecycle information.

#### Preconditions

- The user is authenticated.
- The user has permission to access the relevant architecture information.
- Architecture information is available in Cognigraph.
- An AI provider is configured and available.

#### Trigger

The user wants to obtain architecture information or investigate an architecture-related question without manually navigating the architecture landscape.

#### Main Success Scenario

1. The user opens the AI architecture assistant.
2. The system presents the natural-language question interface.
3. The user enters an architecture-related question.
4. The user submits the question.
5. The system interprets the question and identifies the relevant architecture information.
6. The system retrieves the relevant architecture entities and relationships through Cognigraph application services.
7. The system provides the retrieved architecture information as context to the configured AI provider.
8. The AI provider generates an answer based on the supplied architecture information.
9. The system validates and presents the generated answer.
10. The system displays references to the architecture elements supporting the answer.
11. The user reviews the answer and optionally navigates to the referenced architecture elements.

#### Alternative Flows

- A1: The user asks a question about application dependencies. The system retrieves relevant applications and relationships and presents the findings.

- A2: The user asks a question about potential architecture impacts. The system retrieves relevant dependency and impact information using the capabilities established in UC-004 and UC-005.

- A3: The user asks a question about technology lifecycle risks. The system retrieves relevant technology versions, lifecycle information and affected architecture elements using UC-009.

- A4: The user asks a question about organizational ownership. The system retrieves relevant teams and ownership assignments using UC-007.

- A5: The user asks a question about business capabilities. The system retrieves relevant capabilities and supporting applications using UC-008.

- A6: The user asks a follow-up question. The system uses the available conversation context to interpret the question while retrieving current architecture information where required.

- A7: The user selects an architecture reference in the answer. The system opens the corresponding architecture element detail view.

- A8: The user submits another question within the same conversation.

#### Exception Flows

- E1: The question cannot be interpreted. The system asks the user to clarify the question.

- E2: No relevant architecture information is found. The system informs the user that no matching information is available.

- E3: The available architecture information is insufficient to provide a reliable answer. The system explicitly communicates the limitations.

- E4: The configured AI provider is unavailable. The system informs the user that AI-assisted answering is temporarily unavailable.

- E5: The AI provider returns an invalid or unusable response. The system informs the user without presenting unsupported information as a valid answer.

- E6: The user requests information they are not authorized to access. The system does not disclose the restricted information.

- E7: The architecture retrieval operation cannot be completed. The system informs the user and does not generate an answer based on incomplete retrieval results without communicating the limitation.

#### Postconditions

**Success:**

- An architecture-related answer is presented.
- The answer is grounded in retrieved architecture information.
- Supporting architecture elements are referenced.
- The user can navigate to referenced architecture elements.
- Conversation context is maintained where applicable.

**Failure:**

- No architecture information is modified.
- No unsupported answer is presented as an established architecture fact.
- The user receives an appropriate explanation of the failure.

#### Domain Rules

- Architecture information maintained in Cognigraph is the authoritative source for architecture-related answers.
- AI-generated answers must be grounded in architecture information retrieved from Cognigraph.
- The AI provider must not be treated as an authoritative source of architecture facts.
- The AI assistant must not invent applications, architecture components, relationships, teams, ownership assignments or business capabilities.
- Answers must distinguish documented architecture facts from derived conclusions.
- Answers must reference supporting architecture elements where applicable.
- References must allow navigation to the corresponding architecture element details.
- Missing or incomplete architecture information must be communicated explicitly.
- Potential impacts must not be presented as confirmed business consequences.
- The AI assistant must respect the user's access permissions.
- Architecture information retrieval must be performed through Cognigraph application services.
- The AI provider must not receive unrestricted access to the underlying databases.
- AI interactions must not directly modify architecture information.
- The AI integration must use the provider abstraction established in ADR-003.
- The system must handle unavailable AI providers gracefully.
- Follow-up questions may use conversation context but must retrieve current architecture information where required.
- The system must not present unsupported generated statements as verified facts.
- External internet knowledge retrieval is outside the initial implementation scope.

#### Supported Question Categories

| Category | Description | Related Use Cases |
|---|---|---|
| Application Questions | Questions about applications and their properties | UC-001 |
| Component Questions | Questions about technical architecture components | UC-002 |
| Relationship Questions | Questions about architecture relationships | UC-003 |
| Dependency Questions | Questions about application dependencies | UC-004 |
| Impact Questions | Questions about potential architecture impacts | UC-005 |
| Search Questions | Questions about locating architecture information | UC-006 |
| Ownership Questions | Questions about teams and ownership | UC-007 |
| Business Capability Questions | Questions about business capabilities and supporting applications | UC-008 |
| Technology Lifecycle Questions | Questions about technology versions and lifecycle risks | UC-009 |

#### Answer Information

Where applicable, answers should provide:

| Information | Description |
|---|---|
| Answer | Natural-language response to the question |
| Architecture References | Architecture elements supporting the answer |
| Relationships | Relevant relationships used to derive the answer |
| Analysis Context | Explanation of how the information relates to the question |
| Limitations | Missing or incomplete information affecting the answer |

#### Conversation Context

The system must support follow-up questions within an existing conversation.

Conversation context may be used to resolve references to previously discussed architecture elements and clarify the meaning of subsequent questions.

The system must retrieve current architecture information when required rather than relying exclusively on previously generated answers.

#### AI Integration

The AI assistant must use the provider abstraction established in ADR-003.

Architecture information retrieval and business logic remain within Cognigraph.

The AI provider is responsible for interpreting natural-language questions and generating human-readable answers based on the supplied architecture context.

The AI provider must not receive unrestricted access to the underlying databases.

The AI assistant operates in read-only mode and must not modify architecture information.

The initial implementation does not require a dedicated vector database or independent AI infrastructure unless justified by a concrete requirement.

External internet knowledge retrieval is outside the initial implementation scope.

#### Limitations

The initial implementation focuses on questions that can be answered using architecture information maintained in Cognigraph.

The AI assistant does not replace architecture governance, enterprise architecture expertise or formal impact assessments.

The assistant does not independently modify architecture information or execute architecture changes.

Predictive analytics, autonomous architecture changes, automated decision-making and unrestricted external knowledge retrieval are outside the initial scope.

Answer quality depends on the completeness and correctness of the architecture information maintained in Cognigraph.

#### Related Requirements

- To be mapped to approved functional requirements.


### UC-011: Generate Architecture Recommendations

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner, Component Owner, Business Stakeholder
**Priority:** Could
**Status:** Approved

#### Goal

Enable Enterprise Architects to identify potential architecture improvements and receive AI-generated recommendations based on architecture information maintained in Cognigraph.

The use case supports architecture optimization, technology modernization, dependency simplification, ownership improvements and better alignment between business capabilities and the application landscape.

Recommendations are advisory and require human evaluation before implementation.

#### Preconditions

- The user is authenticated.
- The user has permission to access the relevant architecture information.
- Architecture information is available in Cognigraph.
- An AI provider is configured and available.

#### Trigger

The Enterprise Architect wants to identify potential architecture improvements or requests recommendations concerning a particular application, architecture component, technology or business capability.

#### Main Success Scenario

1. The Enterprise Architect opens the architecture recommendation function.
2. The system presents the available recommendation categories.
3. The Enterprise Architect selects a recommendation category or requests a general architecture assessment.
4. The system identifies the relevant architecture information.
5. The system retrieves the required architecture entities and relationships through Cognigraph application services.
6. The system provides the retrieved architecture information as context to the configured AI provider.
7. The AI provider analyzes the supplied information and generates potential recommendations.
8. The system evaluates the generated response for completeness and supporting evidence.
9. The system presents the recommendations, including their explanations, supporting architecture references, potential benefits, risks and confidence indications.
10. The Enterprise Architect reviews the recommendations.
11. The Enterprise Architect accepts, rejects or defers individual recommendations.
12. The system records the recommendation and its review status.
13. The Enterprise Architect may add optional comments explaining the review decision.

#### Alternative Flows

- A1: The Enterprise Architect requests recommendations for a specific application. The system retrieves the relevant application information, dependencies, ownership and technology associations.

- A2: The Enterprise Architect requests recommendations concerning technology modernization. The system retrieves relevant technology lifecycle information using UC-009.

- A3: The Enterprise Architect requests recommendations concerning application dependencies. The system retrieves relevant dependency information using UC-004.

- A4: The Enterprise Architect requests recommendations concerning business capabilities. The system retrieves relevant capability and application relationships using UC-008.

- A5: The Enterprise Architect requests recommendations concerning organizational ownership. The system retrieves relevant ownership information using UC-007.

- A6: The Enterprise Architect reviews an existing recommendation. The system displays its description, supporting evidence, potential benefits, risks, confidence indication and current status.

- A7: The Enterprise Architect accepts a recommendation. The system changes its status to Accepted.

- A8: The Enterprise Architect rejects a recommendation. The system changes its status to Rejected and allows an optional explanation.

- A9: The Enterprise Architect defers a recommendation. The system changes its status to Deferred.

- A10: The Enterprise Architect marks a recommendation as implemented. The system changes its status to Implemented.

- A11: The Enterprise Architect requests additional recommendations after reviewing an existing assessment.

- A12: The Enterprise Architect adds a comment to an existing recommendation. The system stores the comment together with the recommendation.

#### Exception Flows

- E1: Insufficient architecture information is available. The system informs the user that reliable recommendations cannot be generated.

- E2: The AI provider is unavailable. The system informs the user that recommendation generation is temporarily unavailable.

- E3: The AI provider generates recommendations without sufficient supporting evidence. The system rejects unsupported recommendations or identifies them explicitly as low-confidence investigation hypotheses.

- E4: The generated response is invalid or incomplete. The system informs the user without presenting unsupported recommendations as established facts.

- E5: The user does not have permission to access the relevant architecture information. The system does not disclose restricted information.

- E6: The recommendation cannot be updated because its current status does not permit the requested transition. The system informs the user.

- E7: The architecture information retrieval operation cannot be completed. The system informs the user and communicates any limitations affecting the assessment.

#### Postconditions

**Success:**

- Architecture recommendations are generated and presented.
- Each recommendation contains supporting evidence where applicable.
- Recommendations reference relevant architecture elements.
- The Enterprise Architect can review individual recommendations.
- Recommendation review statuses are recorded.
- Optional review comments are stored.
- Recommendation information remains available for subsequent review.
- Recommendation history is preserved.

**Failure:**

- No architecture information is modified.
- No unsupported recommendation is presented as an established architecture fact.
- Existing recommendation records remain consistent.
- The user receives an appropriate explanation of the failure.

#### Domain Rules

- Architecture information maintained in Cognigraph is the authoritative source for architecture-related recommendations.
- Recommendations must be grounded in architecture information retrieved from Cognigraph.
- The AI provider must not be treated as an authoritative source of architecture facts.
- Every recommendation must provide supporting architecture references where applicable.
- Recommendations must distinguish documented facts from assumptions and derived conclusions.
- Missing or incomplete architecture information must be communicated explicitly.
- Recommendations must explain their rationale.
- Recommendations should identify potential benefits and risks.
- Confidence indications must reflect the strength and completeness of the available evidence.
- Confidence indications must not be presented as statistically validated probabilities.
- The AI assistant must not invent architecture problems or unsupported dependencies.
- The AI assistant must respect the user's access permissions.
- Architecture information retrieval must be performed through Cognigraph application services.
- The AI provider must not receive unrestricted access to the underlying databases.
- AI-generated recommendations must not directly modify architecture information.
- Human architects remain responsible for evaluating and approving recommendations.
- Accepting a recommendation does not constitute approval to implement an architecture change.
- Actual architecture changes remain subject to established architecture governance and ADR processes.
- Recommendation records must remain available after their status changes.
- Recommendation status changes must be recorded.
- Recommendations must be persisted as first-class Cognigraph domain entities.
- Review comments are optional.
- Rejection explanations are optional.
- Recommendations must not automatically create or approve Architecture Decision Records.

#### Recommendation Categories

| Category | Description |
|---|---|
| Application Landscape Optimization | Identify potential application consolidation and functional overlap opportunities. |
| Technology Modernization | Identify opportunities to address outdated or unsupported technologies. |
| Architecture Simplification | Identify potential opportunities to reduce unnecessary architectural complexity. |
| Ownership and Governance | Identify incomplete ownership information and governance gaps. |
| Business Alignment | Identify potential gaps or improvement opportunities between business capabilities and the application landscape. |

#### Recommendation Information

| Attribute | Description |
|---|---|
| Identifier | Unique recommendation identifier |
| Title | Recommendation title |
| Description | Description of the proposed improvement |
| Category | Recommendation category |
| Rationale | Explanation of why the recommendation was generated |
| Supporting Evidence | Architecture elements and relationships supporting the recommendation |
| Potential Benefits | Expected advantages of pursuing the recommendation |
| Potential Risks | Risks and limitations associated with the recommendation |
| Confidence | High, Medium or Low |
| Creation Date | Date when the recommendation was generated |
| Status | Current recommendation lifecycle status |
| Review Comments | Optional comments added during recommendation review |

#### Recommendation Confidence

| Level | Description |
|---|---|
| High | Strong supporting evidence exists in the documented architecture. |
| Medium | Supporting evidence exists, but additional validation is required. |
| Low | Limited evidence is available and the recommendation is primarily an investigation hypothesis. |

Confidence indications represent the strength of the available evidence and must not be interpreted as statistically validated probabilities.

#### Recommendation Lifecycle

The initial implementation supports the following recommendation statuses:

| Status | Description |
|---|---|
| Proposed | Recommendation generated by Cognigraph. |
| Accepted | Enterprise Architect agrees that the recommendation is worth pursuing. |
| Rejected | Enterprise Architect determines that the recommendation is not appropriate. |
| Deferred | Recommendation is valid but postponed. |
| Implemented | The recommended improvement has been implemented. |

Recommendation status changes must be recorded.

Acceptance of a recommendation does not authorize or automatically trigger architecture changes.

#### Recommendation Persistence

Architecture recommendations must be stored as first-class Cognigraph domain entities.

Recommendations must remain available independently of the AI conversation that generated them.

The system must preserve recommendation information, supporting evidence, review decisions and lifecycle status.

Review comments may be added by authorized users.

#### AI Integration

The recommendation functionality must use the provider abstraction established in ADR-003.

Architecture information retrieval and business logic remain within Cognigraph.

The AI provider is responsible for analyzing supplied architecture information and generating potential improvement recommendations.

The AI provider must not receive unrestricted access to the underlying databases.

The AI assistant operates in advisory mode and must not modify architecture information.

Recommendations must be explainable and traceable to their supporting architecture information.

The AI assistant must not automatically create or approve ADRs.

#### Limitations

The initial implementation focuses on recommendations derived from architecture information maintained in Cognigraph.

Automated architecture changes, autonomous decision-making, predictive optimization and automated execution of migration activities are outside the initial scope.

Cognigraph does not guarantee that generated recommendations are architecturally optimal or appropriate for every organizational context.

Recommendations require evaluation by qualified Enterprise Architects before implementation.

The quality of recommendations depends on the completeness and correctness of the architecture information maintained in Cognigraph.

#### Related Requirements

- To be mapped to approved functional requirements.

## 9. Architecture Governance

### UC-012: Review Architecture Change History

**Primary Actor:** Enterprise Architect
**Secondary Actors:** Application Owner, Component Owner, Business Stakeholder
**Priority:** Should
**Status:** Approved

#### Goal

Enable users to review historical changes to architecture information and understand how the Cognigraph architecture landscape has evolved over time.

The use case provides traceability of architecture changes, including information about who performed a change, when it occurred and which architecture elements were affected.

#### Preconditions

- The user is authenticated.
- The user has permission to access the relevant architecture information.
- Architecture change history is available.

#### Trigger

The user wants to investigate historical architecture changes, review the history of a particular architecture element or understand changes that occurred across the architecture landscape during a specific period.

#### Main Success Scenario

1. The user opens the architecture change history function.
2. The system presents the available change history.
3. The user selects a particular architecture element or requests an overview of changes across the architecture landscape.
4. The system retrieves the relevant change records.
5. The system displays the recorded changes, including timestamps, responsible users, affected elements and change descriptions.
6. The user selects a particular change record.
7. The system displays the detailed change information, including previous and new values where applicable.
8. The user reviews the change and optionally navigates to the affected architecture element.

#### Alternative Flows

- A1: The user opens the history of a specific application. The system displays all recorded changes associated with that application.

- A2: The user opens the history of an architecture component. The system displays all recorded changes associated with that component.

- A3: The user reviews relationship changes. The system displays added and removed architecture relationships.

- A4: The user filters changes by date range. The system displays only changes within the selected period.

- A5: The user filters changes by responsible user. The system displays changes performed by the selected user.

- A6: The user filters changes by architecture element type or operation. The system displays matching records.

- A7: The user compares historical and current architecture information. The system displays the recorded differences where sufficient historical information is available.

- A8: The user investigates a deleted architecture element. The system displays its historical information and deletion record.

- A9: The user reviews changes associated with an architecture recommendation. The system displays related change records where an explicit association exists.

#### Exception Flows

- E1: No change history exists for the selected architecture element. The system displays an appropriate empty state.

- E2: The requested historical information is incomplete. The system identifies the missing information.

- E3: The responsible user is no longer available. The system preserves the historical change record and displays the available attribution information.

- E4: The requested architecture element has been deleted. The system displays its historical information where available.

- E5: The user does not have permission to access the requested information. The system does not disclose restricted information.

- E6: The change history cannot be retrieved. The system informs the user without modifying existing records.

#### Postconditions

**Success:**

- Historical architecture changes are displayed.
- Change attribution and timestamps are available.
- Previous and new values are displayed where recorded.
- The user can navigate to affected architecture elements where they still exist.
- Relevant historical information remains available independently of subsequent architecture changes.

**Failure:**

- No architecture information is modified.
- Existing change history remains intact.
- The user receives an appropriate explanation of the failure.

#### Domain Rules

- Architecture changes must be recorded consistently.
- All relevant business data modifications must generate audit records, regardless of whether changes originate from the user interface or application services.
- Technical operations such as database maintenance are outside the scope of architecture change history.
- Each change record must have a unique identifier.
- Each change record must contain a timestamp.
- Change timestamps must use a consistent time standard, preferably UTC.
- Each change record must identify the responsible user where available.
- Each change record must identify the affected architecture element.
- Change records must identify the type of operation performed.
- Previous and new values must be recorded for relevant attribute changes.
- Creation and deletion operations must be recorded.
- Relationship additions and removals must be recorded.
- Changes to architecture relationships must identify the affected source and target elements.
- Historical records must remain available after an architecture element is deleted.
- Historical records must not be modified or deleted through normal application functionality.
- Change history must respect the user's access permissions.
- Missing historical information must not be presented as complete.
- Changes to recommendation status and review comments must be recorded.
- Recommendation-related architecture changes may be associated with the corresponding recommendation where an explicit association exists.
- Change history represents recorded system activity and does not automatically constitute formal architecture approval.
- Viewing architecture information does not generate architecture change history records.
- Historical information cannot be restored through the initial implementation.

#### Recorded Change Information

| Attribute | Description |
|---|---|
| Identifier | Unique change record identifier |
| Timestamp | Date and time when the change occurred |
| User | User responsible for the change, where available |
| Operation | Created, Updated, Deleted, Relationship Added or Relationship Removed |
| Element Type | Type of affected architecture element |
| Element Identifier | Identifier of the affected architecture element |
| Element Name | Name of the affected element at the time of the change, where available |
| Previous Values | Relevant values before the change |
| New Values | Relevant values after the change |
| Description | Human-readable description of the change |

#### Supported Architecture Elements

Change history must initially cover:

- Applications
- Architecture Components
- Architecture Relationships
- Teams and Ownership Assignments
- Business Capabilities
- Technologies and Technology Associations
- Architecture Recommendations

#### Change History Overview

The system should provide an overview of architecture changes across the architecture landscape.

Users should be able to filter changes by:

- Date range.
- Responsible user.
- Architecture element type.
- Operation type.
- Specific architecture element.

The overview should provide sufficient information to identify relevant changes and navigate to their details.

#### Historical Comparison

The system should support comparison of historical and current architecture information where sufficient historical data is available.

Comparisons should identify:

- Added information.
- Modified information.
- Removed information.

The initial implementation focuses on recorded changes and does not require full temporal reconstruction of the entire architecture landscape.

#### Audit History Integrity

Change history records must be immutable through normal application functionality.

Changes to architecture information and their corresponding history records must be handled consistently.

Historical records must remain available independently of the current state of the affected architecture elements.

All relevant business data modifications must be recorded regardless of whether they originate from the frontend or backend application services.

The initial implementation does not provide functionality to restore historical architecture states.

#### Limitations

The initial implementation focuses on recording and reviewing architecture changes.

Full architecture version control, arbitrary historical state reconstruction, automatic rollback and sophisticated temporal queries are outside the initial scope.

Change history does not replace formal architecture governance, approval workflows or ADR management.

Changes made outside Cognigraph are not automatically captured unless explicitly imported or recorded.

Viewing architecture information is not recorded as an architecture change event.

#### Related Requirements

- To be mapped to approved functional requirements.

## 10. Data Import and Integration

### UC-013: Import Architecture Data

**Primary Actor:** Enterprise Architect
**Secondary Actors:** External Data Source
**Priority:** Should
**Status:** Approved

#### Goal

Enable authorized users to import architecture information from external sources into Cognigraph using supported structured file formats.

The use case provides a controlled import process that validates incoming information before applying changes to the architecture landscape.

#### Preconditions

- The user is authenticated.
- The user has permission to import architecture information.
- The architecture landscape exists.
- The user has an import file in a supported format.

#### Trigger

The user wants to introduce architecture information from an external source into Cognigraph.

#### Main Success Scenario

1. The user opens the architecture data import function.
2. The user selects a supported import format.
3. The user uploads an architecture data file.
4. The system reads and parses the uploaded file.
5. The system validates the imported architecture information.
6. The system presents an import preview, including the records to be created or updated.
7. The user reviews the import results.
8. The user confirms the import.
9. The system applies the validated changes to the architecture landscape.
10. The system displays an import summary.

#### Alternative Flows

- A1: The user uploads a CSV file. The system processes the file according to the supported CSV import specification.
- A2: The user uploads a JSON file. The system processes the file according to the supported JSON import specification.
- A3: The import contains existing architecture components. The system identifies existing records according to the defined matching rules.
- A4: The import contains new architecture components. The system identifies them as records to be created.
- A5: The import contains updated architecture information. The system identifies the affected records and presents the proposed changes.
- A6: The user reviews the import preview and cancels the operation. The system does not apply the proposed changes.
- A7: The import contains optional attributes that are not supported by the current model. The system handles these attributes according to the import specification.

#### Exception Flows

- E1: The uploaded file has an unsupported format. The system rejects the file and informs the user.
- E2: The file cannot be parsed. The system reports the parsing error.
- E3: The imported information contains invalid attributes. The system identifies the affected records and validation errors.
- E4: The import contains references to nonexistent architecture components. The system reports the unresolved references.
- E5: The import contains duplicate records. The system identifies potential duplicates according to the defined matching rules.
- E6: The import contains invalid relationships. The system rejects the affected relationships and reports the validation errors.
- E7: The import cannot be completed due to a system error. The system informs the user and ensures that partially applied changes do not leave the architecture landscape in an inconsistent state.
- E8: The user does not have permission to perform imports. The system rejects the operation.

#### Postconditions

**Success:**

- Validated architecture information has been imported.
- Newly created and updated architecture information is available in Cognigraph.
- Relationships reference valid architecture components.
- Relevant changes have been recorded in architecture change history.
- The user receives an import summary.

**Failure:**

- Invalid architecture information is not applied.
- The existing architecture landscape remains consistent.
- The user receives information about the import failure.

#### Domain Rules

- Only authorized users may import architecture information.
- The initial implementation shall support structured CSV and JSON files.
- The import process must validate incoming information before applying changes.
- Imported architecture components must conform to the Cognigraph domain model.
- Imported relationships must reference existing or successfully imported architecture components.
- Relationship types must conform to the supported relationship definitions.
- Duplicate detection must follow explicitly defined matching rules.
- The import process must distinguish between new and existing architecture information.
- Import operations must preserve architecture data integrity.
- Changes resulting from imports must generate the corresponding audit records.
- Import validation errors must be available to the user.
- The system must provide an import summary after successful processing.
- The internal integration boundary must separate external data formats from the Cognigraph domain model.
- Additional integration adapters may be introduced in future versions without requiring changes to the core domain model.

#### Supported Import Formats

The initial implementation shall support:

- CSV
- JSON

Each format must have a documented import specification describing the expected structure, attributes and relationship references.

#### Import Processing

The import process consists of the following conceptual stages:

1. File upload.
2. Parsing.
3. Data mapping.
4. Validation.
5. Import preview.
6. User confirmation.
7. Import execution.
8. Import summary.

The initial implementation does not require asynchronous processing or a dedicated integration platform.

#### Integration Boundary

External data formats and source-specific representations must be translated into Cognigraph's internal domain representation through a defined integration boundary.

The core domain modules must not depend directly on external file formats or source-specific integration libraries.

The initial implementation focuses on file-based imports.

Additional external system adapters and integration mechanisms may be introduced in future versions.

#### Limitations

The initial implementation focuses on controlled, user-initiated file imports.

The following capabilities are outside the initial scope:

- Direct integrations with enterprise architecture platforms.
- CMDB connectors.
- Scheduled imports.
- Automatic synchronization.
- Bidirectional synchronization.
- Public integration APIs.
- Event-driven integration infrastructure.
- Enterprise integration middleware.

#### Related Requirements

- FR-028: Architecture Data Import
- FR-029: Import Validation
- FR-030: Import Error Reporting
- FR-031: Import Preview
- FR-032: Integration Extensibility