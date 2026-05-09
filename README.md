# Harness Engineering Starter

An open starter repository for building **agent-facing engineering harnesses**.

Use this project as a reference for structuring repository-native rules, workflow documents, design docs, domain entry docs, generated artifacts, and local Skills in a way that both humans and coding agents can follow.

This starter is meant to work **with coding agents**, not instead of them. You can adapt it for Codex, Claude Code, Gemini, OpenCode, or similar coding-agent workflows.

## What This Project Is

This repository is a documentation-first starter for teams that want a clear, inspectable harness around agent-assisted engineering work.

It is especially useful for **business and product projects** where agents need explicit execution rules, delivery flow, documentation boundaries, and domain-specific constraints.

It should be treated as an operating harness around a coding agent inside a real repository. Most constraints in this starter are not universal software laws. They are project-facing rules that shape how an agent should work inside business or product delivery contexts.

It helps you define:

- a stable `AGENTS.md` entry point
- execution paths and quality gates
- requirement, plan, and task document flow
- architecture documentation expectations
- backend and frontend rule entry points
- generated artifact conventions
- repository-local Skills for specialized workflows

## What This Project Is Not

- Not an application framework
- Not a language-specific architecture template
- Not a code generator by itself
- Not a replacement for your actual system architecture
- Not a universal rulebook for every repository or every agent

This starter gives you the **governance and documentation skeleton** around implementation work.

It is not opinionated about one specific coding agent. The point is to give any capable coding agent a stable operating frame inside a real software project.

## Core Concepts

### 1. `AGENTS.md` is the entry point

Use `AGENTS.md` to define global rules, communication style, routing rules, and Git constraints.

### 2. `WORKFLOW.md` controls execution

Use `docs/WORKFLOW.md` to decide whether a task should:

- go straight into implementation
- go through `SPEC -> PLAN -> TASK`
- split into one or multiple task documents
- pass lightweight or full quality gates

### 3. `SPEC`, `PLAN`, and `TASK` are separate artifacts

- `SPEC.md`: requirement understanding
- `PLAN.md`: technical design and implementation plan
- `TASK.md`: executable task breakdown and progress tracking

### 4. `ARCHITECTURE.md` explains the actual system shape

Use `docs/ARCHITECTURE.md` to document real modules, boundaries, dependency direction, and data flow for your project.

### 5. Domain entry docs route to specialized rules

- `docs/BACKEND.md`
- `docs/FRONTEND.md`
- `docs/DESIGN.md`

These files should stay short and route work into more detailed rule documents.

### 6. Generated artifacts stay separate

Generated outputs should go under `docs/generated/<work_id>/`, for example:

- `docs/generated/<work_id>/sql/`
- `docs/generated/<work_id>/api/`

Do not mix generated artifacts with hand-written rules or source code.

## Repository Structure

```text
.
├── .agents/
│   └── skills/
├── AGENTS.md
└── docs/
    ├── ARCHITECTURE.md
    ├── WORKFLOW.md
    ├── SPEC.md
    ├── PLAN.md
    ├── TASK.md
    ├── DESIGN.md
    ├── BACKEND.md
    ├── FRONTEND.md
    ├── spec-docs/
    ├── plan-docs/
    ├── task-docs/
    │   ├── active/
    │   └── completed/
    ├── generated/
    ├── backend-rules/
    └── frontend-rules/
```

## How To Use This Starter

### Step 1. Fork or copy the repository

Create a new repository from this starter and keep only the documents that match your engineering workflow.

This starter is designed to be **modified aggressively** for your own team, product, and agent stack. Treat it as a starting point, not as a fixed standard.

### Step 2. Replace the placeholders with your real structure

Start by customizing:

- `AGENTS.md`
- `docs/ARCHITECTURE.md`
- `docs/WORKFLOW.md`
- `docs/BACKEND.md`
- `docs/FRONTEND.md`
- `docs/DESIGN.md`

The most important change is usually `ARCHITECTURE.md`: describe your real modules, boundaries, and data flow instead of leaving generic guidance in place.

### Step 3. Add domain-specific rule documents

Put specialized rules under:

- `docs/backend-rules/`
- `docs/frontend-rules/`

Examples:

- backend stack constraints
- SQL or persistence rules
- logging and exception rules
- review rules
- testing rules
- frontend component rules
- accessibility rules
- API documentation rules

### Step 4. Add local Skills when repetition appears

Use `.agents/skills/` for specialized, repeatable workflows such as:

- schema generation
- API documentation generation
- test acceptance workflows
- domain-specific review workflows

Keep global process rules in `AGENTS.md` and `docs/WORKFLOW.md`. Use Skills for repeated specialized execution patterns.

### Step 5. Run your first feature through the flow

For a substantial task, follow this sequence:

1. Write or generate `spec.md`
2. Write or generate `plan.md`
3. Generate one or more task documents
4. Implement task by task
5. Pass the required quality gate
6. Commit task-by-task
7. Archive the finished task docs

## Recommended Feature Flow

```mermaid
flowchart TD
    A[Receive task] --> B[Read AGENTS.md]
    B --> C[Read WORKFLOW.md]
    C --> D{Small change?}
    D -->|Yes| E[Implement directly]
    D -->|No| F[Write spec.md]
    F --> G[Write plan.md]
    G --> H[Generate task docs]
    H --> I[Implement task by task]
    I --> J[Review and testing]
    J --> K[Commit current task]
    K --> L[Deliver and archive]
```

## Generated Artifacts

Use `docs/generated/<work_id>/` for machine-produced outputs only.

Typical examples:

- schema files
- API docs
- snapshots
- generated reference data

Recommended structure:

- `docs/generated/<work_id>/sql/`
- `docs/generated/<work_id>/api/`

## Local Skills

This starter includes a local Skills directory at `.agents/skills/`.

You can use it to keep repository-local, specialized automation guidance close to the project.

## What To Customize First

If you only have time to customize a few files, do these first:

1. `AGENTS.md`
2. `docs/ARCHITECTURE.md`
3. `docs/WORKFLOW.md`
4. `docs/BACKEND.md` and `docs/FRONTEND.md`

Those files define the entry rules, actual structure, execution flow, and domain routing.

## License

This repository is licensed under the MIT License. See `LICENSE` for details.
