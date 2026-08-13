# 0001 — Keep the specification independent of the orchestration CLI

## Status

Accepted for the specification phase.

## Context

WordPress repositories are primarily PHP, but the gauntlet also needs to orchestrate Docker, Playwright, JavaScript tools, services, parallel work, and artifacts. A PHP CLI would feel native to WordPress projects. A Node CLI would align naturally with Playwright and cross-platform process orchestration. A shell-only implementation would minimize an additional runtime but make portability and structured configuration harder.

## Decision

Define roles, policies, profiles, evidence, and tool adapters independently from the future CLI language.

The initial distribution should prefer a small host CLI that depends on Docker and delegates inspections to a versioned container image. Both PHP and Node remain viable for that host CLI. The decisive prototype criteria are:

- installation friction across macOS and Linux;
- Docker and Compose orchestration quality;
- structured parallel execution and cancellation;
- configuration/schema support;
- Playwright integration;
- release packaging and self-update story;
- contributor familiarity.

## Consequences

- This repository can guide manual, Composer-script, npm-script, or CI implementations immediately.
- Tool choices do not force the CLI language.
- A later prototype decision can be reversed without rewriting the inspection contract.
- The container remains the main reproducibility boundary.
