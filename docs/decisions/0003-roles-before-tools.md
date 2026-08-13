# 0003 — Define roles independently from tools

## Status

Accepted.

## Context

Quality systems often become lists of preferred tools. Tools age, overlap, and change ownership. When the purpose of a tool is implicit, replacing it can silently remove an important inspection or duplicate another one without adding evidence.

## Decision

The stable gauntlet contract is expressed as inspection roles. Tool documents map implementations to roles and state their limits. Repository profiles select roles, then choose suitable tools.

## Consequences

- PHPMD can be replaced without abandoning complexity budgets.
- Playwright can provide acceptance, visual, and accessibility evidence without collapsing those distinct policies into one role.
- Tool upgrades and replacements can be evaluated by evidence equivalence.
- A repository can use native alternatives while remaining conformant.
