# WORKFLOW.md

## 1. Purpose

Use this file to choose the execution path for a task before doing any real work.

## 2. Priority

- Explicit user instructions take priority.
- If the user explicitly asks for direct implementation, specific documents, or a specific order, follow that request.
- Do not violate factual accuracy, safety boundaries, or repository hard rules.

## 3. Entry Rule

- Every task must start with a workflow decision.
- Do not jump directly into analysis, implementation, review, or delivery before choosing a path.
- After choosing a path, tell the user which path you selected, why, and what comes next.

## 4. Main Paths

```mermaid
flowchart TD
    A[Receive task] --> B{User explicitly defines execution style}
    B -->|Yes| C[Follow user-defined path]
    B -->|No| D{Small local change?}
    D -->|Yes| E[Direct execution path]
    D -->|No| F[Documented path]
    F --> G[SPEC]
    G --> H[PLAN]
    H --> I{Single task or multiple tasks?}
    I -->|Single| J[Generate task.md]
    I -->|Multiple| K[Generate tasks.md and task-xx files]
    J --> C
    K --> C
    E --> C
    C --> L{Code change involved?}
    L -->|No| M[Deliver]
    L -->|Yes| N{Low risk?}
    N -->|Yes| O[Lightweight quality gate]
    N -->|No| P[Full review and testing gate]
    O --> Q{Passed?}
    P --> Q
    Q -->|No| C
    Q -->|Yes| R{Task doc exists?}
    R -->|No| M
    R -->|Yes| S[Commit current task code]
    S --> M
```

## 5. Direct Execution Path

- Use this path for small, local, low-risk changes.
- Typical cases:
  - small bug fixes
  - naming fixes
  - small SQL corrections
  - isolated config or copy changes
- If the scope grows during execution, stop and switch to the documented path.

## 6. Documented Path

- Use this path for new features, large changes, cross-module work, major refactors, structural changes, or unclear impact.
- Default order:
  1. Generate `spec.md`
  2. Generate `plan.md`
  3. Decide whether to create one task doc or multiple task docs
  4. Generate task docs
  5. Implement
  6. Run quality gates
  7. Deliver
  8. Archive

## 7. Task Splitting Rules

- A plan may map to one task doc or multiple task docs.
- Split into multiple task docs when the plan includes:
  - multiple independent sub-goals
  - multiple modules or bounded areas
  - phased rollout or phased validation
  - complex dependencies
  - too much execution detail for one task file
- Single-task path:
  - `./task-docs/active/<work_id>/task.md`
- Multi-task path:
  - `./task-docs/active/<work_id>/tasks.md`
  - `./task-docs/active/<work_id>/task-01-<topic>.md`
  - `./task-docs/active/<work_id>/task-02-<topic>.md`

## 8. Quality Gates

- Every code-changing task must pass a quality gate before delivery.
- Low-risk changes require at least:
  - lightweight self-review
  - minimal targeted validation
- Higher-risk changes require:
  - review
  - testing / acceptance
- If the gate fails, go back to implementation and repeat the gate.

## 9. Commit Step

- Each completed task must be committed before the next task starts.
- If a plan is split into multiple task docs, each task should be committed separately.
- Commit only the code for the current task.
- Follow the repository Git rules from `AGENTS.md`.

## 10. Artifact Output Rules

- Reuse one `work_id` across `spec`, `plan`, `task`, and generated outputs.
- Generated artifacts are allowed only when the task explicitly requires them.
- Use:
  - `./generated/<work_id>/sql/` for schema, DDL, and SQL reference outputs
  - `./generated/<work_id>/api/` for API docs, API change docs, and API snapshots

## 11. Archive Rules

- Archive task docs by moving the whole `./task-docs/active/<work_id>/` directory into `./task-docs/completed/<work_id>/`.

## 12. Final Rules

- Always choose a path first.
- Do not run a silent workflow.
- Use the documented path for significant work.
- Use the direct path only for truly local, low-risk work.
- Commit task-by-task, not in bulk.
