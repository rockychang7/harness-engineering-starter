# BACKEND.md

Use this file as the backend rules entry point.

It should route backend tasks into more specific backend rules rather than storing every backend detail directly.

Detailed backend rules should be split into `./backend-rules/` when the rule set grows beyond a short entry document.

## What Belongs Here

- backend hard rules
- backend code structure rules
- backend review entry rules
- backend testing entry rules
- generated artifact routing for backend work

## Expected Specialized Areas

- tech stack
- data access and SQL
- logging and exception handling
- code review
- testing and acceptance
- schema generation
- API doc generation

## Routing Rule

- Backend implementation work should load backend-specific rule documents before coding, reviewing, or testing.
- Keep `BACKEND.md` short. Put concrete backend rules, standards, and workflow details in `./backend-rules/` and route to them from here.
