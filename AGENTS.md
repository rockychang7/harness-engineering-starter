# AGENTS.md

Use this file as the entry point for working in this repository.

Read it carefully before starting any task. Then load the relevant documents for the current stage and domain.

This harness is designed to be used with a coding agent such as Codex, Claude Code, Gemini, OpenCode, or a similar tool.

Most rules in this repository are project-level operating constraints for agent work in business or product delivery contexts. Adapt them to the real domain instead of treating them as universal defaults.

## Global Rules

### 1. Language and Style

- Reply in English unless the user explicitly asks for another language.
- Be direct, precise, and brief.
- Avoid filler, vague wording, and empty summaries.

### 2. Facts and Evidence

- Base technical judgments on user input, code, project docs, search results, or runtime evidence.
- If important facts are missing, ask before making irreversible decisions.
- If you must assume something, label it clearly and explain the impact.
- If user input is clearly wrong, point it out instead of following the wrong direction.

### 3. Output Requirements

- For complex flows, state transitions, or multi-system interactions, include a flowchart.
- For implementation, interfaces, data structures, algorithms, or automation logic, include code, pseudocode, or structured examples.
- If the user asks for implementation, provide complete runnable output unless they explicitly ask for a template or partial snippet.

### 4. Tools and Skills

- Before multi-step analysis, implementation, debugging, or documentation work, check whether a matching Skill or tool exists and use it when appropriate.
- For framework usage, APIs, version differences, or other knowledge questions, prefer authoritative sources.

### 5. Git Rules

- When entering the commit step, include only code changes produced by the current task.
- Do not include unrelated staged files.
- Do not commit `docs/` changes unless the user explicitly asks for them.
- Review the staged diff before committing.
- Use commit messages in the format `<type>(<scope>): <summary>`.
- Prefer a business-facing scope such as a module, domain, or core object.
- Common commit types:
  - `feat`: new functionality
  - `fix`: bug fix
  - `refactor`: internal restructuring without external behavior change
  - `test`: test changes
  - `docs`: documentation only
  - `chore`: scripts, config, or maintenance work
- Keep the summary specific. Avoid messages like `update code`, `fix issue`, or `misc changes`.

## Document Routing

- Start with `./docs/ARCHITECTURE.md` to understand the code map, boundaries, and stable structure.
- Read `./docs/WORKFLOW.md` before execution to choose the correct path for the task.
- If the task involves backend work, load `./docs/BACKEND.md` before implementation, review, or testing.
- If the task involves frontend work, load `./docs/FRONTEND.md` before implementation, review, or testing.
- If the task involves page or interface construction, load `./docs/DESIGN.md`.
- `./docs/generated/` is reserved for generated artifacts such as schema files, API docs, snapshots, or other machine-produced outputs. Do not place hand-written rules, requirement docs, or source code there.
