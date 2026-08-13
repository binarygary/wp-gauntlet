# 0002 — Treat Gherkin as an optional presentation layer

## Status

Accepted.

## Context

Behavior-driven development is a collaboration and discovery practice. Gherkin is one notation for expressing examples. Playwright is a browser automation and assertion engine. Confusing these concepts can create a large step-definition layer without improving behavioral clarity.

## Decision

The gauntlet requires executable acceptance evidence for critical user flows. It does not require Gherkin.

Repositories may add Gherkin when non-developer stakeholders actively read or author scenarios and the shared vocabulary improves discovery. Those scenarios must still bind to a real execution layer such as Playwright when browser behavior is under inspection.

## Consequences

- Plain Playwright tests can satisfy the acceptance role.
- Gherkin scenarios without executable assertions do not count as passing evidence.
- Teams avoid the maintenance cost of a step-definition abstraction unless it produces collaboration value.
