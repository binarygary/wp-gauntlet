# WordPress integration

## Risk

Code that works in isolation fails when WordPress loads it, invokes hooks, applies capabilities, resolves REST routes, persists metadata, runs queries, or interacts with other extensions.

## Why this inspection exists

WordPress is an event-driven runtime with global state and database-backed APIs. Unit tests cannot establish that registrations, hook priorities, schemas, queries, and lifecycle behavior work against an actual WordPress test installation.

## Passing evidence

- WordPress boots with the component activated;
- hooks, filters, REST endpoints, capabilities, cron, metadata, and queries behave as declared;
- activation, deactivation, migration, and uninstall behavior are tested when present;
- database state is isolated and reset between tests;
- PHP warnings, notices, and deprecations fail or are captured as explicit debt.

## Starting policy

Require integration tests for every boundary with WordPress core and for every production bug caused by a mistaken WordPress assumption.

## False confidence

An integration test can prove an API interaction while still missing the browser-visible workflow and presentation regressions built on top of it.
