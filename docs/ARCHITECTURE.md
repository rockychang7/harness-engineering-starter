# ARCHITECTURE.md

## 1. Purpose

Use this file to describe a project's stable architecture.

It should explain the real system shape: major modules, layer responsibilities, dependency direction, and data flow. It should not focus on workflow steps, repository process rules, or feature-specific implementation details.

## 2. What This File Should Answer

A good `ARCHITECTURE.md` should help an engineer or agent answer these questions quickly:

- What are the main parts of the system?
- What does each part own?
- How do those parts depend on each other?
- How does data move through the system?
- What boundaries must remain stable?

## 3. What To Include

For a real project, this file should usually describe:

- the overall system shape
- major frontend and backend modules
- shared modules or platform modules
- layer responsibilities
- dependency rules
- primary user flow and system flow
- stable architectural constraints

Do not turn this file into a task plan, onboarding guide, coding-style handbook, or API reference.

## 4. Recommended Sections

For most projects, `ARCHITECTURE.md` should include:

- Project overview
- Module map
- Frontend structure
- Backend structure
- Shared or infrastructure modules
- Dependency rules
- Data flow
- Boundary rules
- Architecture diagrams when the system is non-trivial

## 5. Frontend Structure Guidance

If the project has a frontend, the architecture document should explain things such as:

- applications, sites, or clients
- routes, pages, or screens
- shared UI and design system layers
- state ownership and data-fetching boundaries
- API client or integration boundaries

Typical responsibilities may look like this:

- UI layer: presentation, layout, and interaction rendering
- Application layer: page composition, client-side flow control, and local state coordination
- Data access layer: API calls, query management, caching, and client-side adapters

The exact names depend on the project. The document should describe the real structure, not force a framework-specific pattern.

## 6. Backend Structure Guidance

If the project has a backend, the architecture document should explain things such as:

- public APIs or service entry points
- business or domain logic layers
- data access boundaries
- background jobs, async workers, and integration points
- persistence and external dependency boundaries

Typical responsibilities may look like this:

- API layer: request handling, input validation, and response shaping
- Application or domain layer: business orchestration and state transitions
- Data layer: persistence access, queries, and storage abstractions
- Integration layer: external services, queues, callbacks, or scheduled work

Again, the document should describe the real project structure rather than a language-specific template.

## 7. Dependency Guidance

The architecture document should also state which directions are allowed, for example:

- UI depends on application logic, not on persistence details
- API entry points depend on business logic, not directly on low-level storage details
- shared modules should not depend on feature modules
- generated artifacts should not be treated as the source of truth for architecture rules

The exact rules should reflect the project, but the dependency direction should be explicit.

## 8. Data Flow Guidance

The file should explain the main system flows in concrete terms.

Typical flows may include:

- user interaction -> frontend state update -> API request -> backend logic -> persistence -> response -> UI update
- external event -> backend processing -> state update -> async side effects
- scheduled job -> domain logic -> storage update -> notification or downstream integration

Example patterns:

- `UI -> API Client -> Backend API -> Business Logic -> Data Layer`
- `UI -> Application State -> API Client -> Backend API`
- `External Event -> Worker / Job -> Business Logic -> Data Layer`

These are examples only. The real file should document the actual flows that matter in the project.

## 9. Flow Diagram Example

```mermaid
flowchart TD
    A[User Interaction] --> B[Frontend UI]
    B --> C[Frontend Application Layer]
    C --> D[API Client]
    D --> E[Backend API Layer]
    E --> F[Business Logic]
    F --> G[Data Layer]
    F --> H[External Integration]
    G --> I[(Database or Storage)]
    H --> J[Third-Party Systems]
```

## 10. Final Rule

If someone reads `ARCHITECTURE.md`, they should leave with a clear mental model of the project's real modules, responsibilities, dependency direction, and data movement. If the file only describes repository documents or internal process files, it is too shallow.
