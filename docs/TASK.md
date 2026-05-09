# TASK.md

## 1. Purpose

Use this file to define how an agent should turn `plan.md` into executable tracked task documents.

The goal of task docs is to break work into units that are actionable, trackable, and easy to report.

## 2. Principles

- Split tasks from a confirmed `plan.md`.
- Keep task units executable and bounded.
- Track status honestly during execution.
- Use one task doc only when the work is small enough.
- Split into multiple task docs when scope, dependency, or execution depth makes one file hard to manage.

## 3. Task Shapes

- Single task:
  - `task.md`
- Multiple tasks:
  - `tasks.md`
  - `task-01-<topic>.md`
  - `task-02-<topic>.md`

## 4. Required Sections

Each generated task doc should include at least:

- Task objective
- Execution scope
- Dependencies
- Task breakdown
- Status and progress
- Risks or blockers
- Validation requirements
- Current conclusion and next step

## 5. Status Model

Recommended statuses:

- `pending`
- `in_progress`
- `completed`
- `blocked`
- `cancelled`

## 6. Output Rule

- Task docs must stay aligned with the real execution state.
- If the plan becomes invalid during execution, pause and update the user before continuing.
