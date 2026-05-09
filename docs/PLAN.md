# PLAN.md

## 1. Purpose

Use this file to define how an agent should write `plan.md` documents after `spec.md` is confirmed.

The goal of `plan.md` is to turn a confirmed requirement into an executable technical plan.

## 2. Principles

- Use confirmed `spec.md` as the input.
- State the technical direction clearly.
- Identify affected modules, files, interfaces, and data structures.
- Explain trade-offs, risks, and validation strategy.
- Use diagrams for complex flows.

## 3. Required Sections

Each generated `plan.md` should include at least:

- Objective and assumptions
- Technical design summary
- Affected scope
- Expected file-level impact
- Interface and data structure design
- Key implementation changes
- Complex flow explanation
- Risks and trade-offs
- Validation approach

## 4. Writing Flow

```mermaid
flowchart TD
    A[Read confirmed spec.md] --> B[Extract technical objectives]
    B --> C[Choose design direction]
    C --> D[Map affected modules and files]
    D --> E[Design interfaces and data structures]
    E --> F[Describe key code changes]
    F --> G[Add diagrams for complex flows]
    G --> H[State risks and trade-offs]
    H --> I[Define validation strategy]
```

## 5. Output Rule

- Do not move to `task.md` until the plan is clear enough, unless the user explicitly asks to skip that step.
