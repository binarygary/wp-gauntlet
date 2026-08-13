# Acceptance flows

## Risk

Individually correct components fail when assembled into a real user journey across HTTP, JavaScript, WordPress, authentication, and persistence.

## Why this inspection exists

Acceptance flows exercise behavior through the same public surface a user encounters. They catch routing, rendering, browser interaction, permissions, asynchronous updates, and integration failures that lower-level tests cannot see.

The executable browser flow is the inspection. Gherkin is an optional way to describe that flow; it is not a separate kind of evidence.

## Passing evidence

- a real browser completes each critical flow against an isolated WordPress environment;
- assertions use user-visible roles, names, URLs, messages, and resulting state;
- failures retain a trace, screenshot, console output, and relevant server logs;
- test data and authenticated state are deterministic;
- flaky retries are reported rather than silently converted to success.

## Starting policy

Cover a small set of revenue-, publishing-, authentication-, and data-critical journeys. Prefer fewer trustworthy flows over a large brittle UI suite.

## False confidence

A browser test that merely visits pages is a smoke test, not acceptance evidence. A Gherkin scenario without executable assertions is documentation, not a gate.
