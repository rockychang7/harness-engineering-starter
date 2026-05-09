# FRONTEND.md

Use this file as the frontend rules entry point.

It should route frontend tasks into more specific frontend rules rather than storing every frontend detail directly.

Detailed frontend rules should be split into `./frontend-rules/` when the rule set grows beyond a short entry document.

## What Belongs Here

- frontend hard rules
- component and page structure rules
- interaction and state rules
- frontend review entry rules
- frontend testing entry rules
- generated artifact routing for frontend work

## Expected Specialized Areas

- frontend stack
- component architecture
- page composition
- state and data flow
- accessibility
- UI review
- frontend testing

## Routing Rule

- Frontend implementation work should load frontend-specific rule documents before coding, reviewing, or testing.
- Keep `FRONTEND.md` short. Put concrete frontend rules, standards, and workflow details in `./frontend-rules/` and route to them from here.
