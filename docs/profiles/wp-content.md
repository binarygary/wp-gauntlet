# Full wp-content profile

## What the repository owns

A full `wp-content` repository is an application composition: custom plugins, themes, must-use plugins, third-party extensions, configuration-adjacent code, and their interactions. Its gauntlet must test the assembled system while preserving component-level feedback.

## Required core

All primary roles are required except mutation testing, which begins as advisory.

## Scope discovery

The gauntlet must discover and classify:

- custom plugins;
- custom themes and child themes;
- must-use and drop-in code;
- Composer- or deployment-managed third-party components;
- shared JavaScript workspaces;
- generated and uploaded content that must not be inspected as source.

Each first-party component receives its appropriate component profile. The assembled environment then receives integration, acceptance, visual, accessibility, security, compatibility, and performance inspections.

## Cross-component risks

Add explicit evidence for:

- plugin activation order and dependency declarations;
- duplicate hooks, routes, blocks, cron schedules, or global symbols;
- theme/plugin contract assumptions;
- database migrations across coordinated releases;
- object cache, multisite, cron, and filesystem modes used in production;
- third-party update compatibility;
- production-equivalent configuration without production secrets.

## Change selection

Path-based selection may skip unaffected component tests, but system-level smoke and security checks should remain cheap and unconditional. The selection decision itself must appear in the gauntlet evidence.
