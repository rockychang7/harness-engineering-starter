# SPEC.md

## 1. Purpose

Use this file to define how an agent should write `spec.md` documents.

The goal of `spec.md` is to capture requirement understanding from a product and behavior perspective before technical planning starts.

## 2. Principles

- Read all user input and relevant context before writing.
- Focus on what should be built, why it matters, what changes, and what still needs confirmation.
- Do not turn `spec.md` into a technical solution document.
- Separate clear issues from open questions.

## 3. Required Sections

Each generated `spec.md` should include at least:

- Background and goal
- Requirement breakdown
- Impacted areas and modules
- User-visible changes
- Scope and non-goals
- Challenges or contradictions
- Open questions
- Initial acceptance understanding

## 4. Writing Flow

```mermaid
flowchart TD
    A[Read task and context] --> B[Extract goal and background]
    B --> C[Break down requirement details]
    C --> D[Identify impacted areas]
    D --> E[Describe user-visible changes]
    E --> F[Define scope and non-goals]
    F --> G[List contradictions]
    G --> H[List open questions]
    H --> I[Draft acceptance understanding]
```

## 5. Output Rule

- Do not move to `plan.md` until `spec.md` is clear enough, unless the user explicitly asks to skip that step.
