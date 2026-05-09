# DESIGN.md

## 1. Purpose

Use this file to guide agent-driven page, interface, and frontend design work.

This file is a repository-level design document. It defines how design decisions should be documented, reviewed, and translated into implementation.

It should follow the spirit of a good engineering design doc: explain goals, non-goals, constraints, major decisions, and trade-offs. Do not use it as a loose mood board or a raw asset list.

## 2. What It Covers

- Page and screen goals
- Interaction model
- Layout direction
- Typography, spacing, and visual hierarchy
- States and transitions
- Accessibility expectations
- Constraints and trade-offs

## 3. What It Should Not Be

- Not a backlog
- Not a CSS dump
- Not a full API reference
- Not a collection of random visual ideas without rationale

## 4. Recommended Sections

- Context
- Goals
- Non-goals
- Constraints
- Design direction
- Information hierarchy
- Layout and interaction rules
- State coverage
- Accessibility considerations
- Trade-offs and open questions

## 5. Writing Rules

- Start with user goals and product context.
- State what the page or flow is trying to achieve.
- Make design choices explicit instead of implicit.
- Document major trade-offs.
- If multiple layouts or interaction patterns are possible, explain why one was chosen.
- Use diagrams or annotated structure when the flow is complex.

## 6. Implementation Hand-off Rule

- If frontend implementation depends on design decisions, the design document should be clear enough to guide implementation without forcing the agent to guess layout intent, state behavior, or interaction details.
