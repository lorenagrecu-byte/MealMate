---
name: write-spec
description: Creates a feature specification from the existing MealMate template. Use when a feature needs requirements clarified and documented before implementation. If omitted, ambiguous or untestable requirements may reach implementation and cause rework.
---
Write no code in this task.

# Write a feature specification

Follow the checklist in order. If a check fails, return to the previous relevant step, revise the work, and repeat the check before continuing.

- [ ] Read `AGENTS.md`, `docs/specs/TEMPLATE.md`, `docs/decisions.md`, and `docs/state.md`. Read other project documentation relevant to the requested feature.
- [ ] Identify the feature, its users, and any decisions or constraints that affect it. Do not invent requirements that are not supported by the request or project documentation.
- [ ] Ask up to five concise clarification questions about unresolved requirements. Ask only questions that affect the specification, then wait for the user's answers before drafting. If there are no unresolved requirements, continue without asking.
- [ ] Create the specification in `docs/specs/` using the headings and structure from `docs/specs/TEMPLATE.md`. Replace the template guidance with feature-specific content; keep behavior observable and concrete.
- [ ] Verify every behavior can be checked in a browser, with an observable action and expected result. If any behavior is not browser-testable, return to the clarification step or revise the behavior, then verify again.
- [ ] Verify that **Out of scope** explicitly identifies relevant exclusions and makes the feature boundary clear. If it is unclear, return to the clarification or drafting step, then verify again.
- [ ] Present the complete specification to the user and wait for approval before implementation. If the user requests changes, revise the specification and repeat the browser-testability and scope checks before presenting it again.
