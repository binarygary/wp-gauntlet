# Plugin profile

## What the repository owns

A plugin may own PHP services, hooks, REST endpoints, database schema, cron, WP-CLI commands, blocks, admin screens, public UI, or a distributable archive. Select inspections by capability rather than assuming every plugin is alike.

## Core policy

- reproducible environment;
- PHP formatting and WordPress conventions;
- PHPStan with WordPress modeling;
- conditional unit tests when the plugin owns isolated PHP or JavaScript logic;
- WordPress integration tests for hooks, APIs, persistence, lifecycle, and permissions;
- complexity and size budgets;
- dependency, secret, and WordPress security checks;
- PHP and WordPress support edges.

## Capability additions

| Capability | Add these inspections |
|---|---|
| Block or JavaScript application | Jest, build validation, browser acceptance |
| Admin or public UI | Acceptance, visual regression, accessibility |
| Custom tables or migrations | Fresh install, forward migration, rollback/repair policy, uninstall behavior |
| REST or AJAX | Authentication, authorization, nonce/capability, schema, error-path integration tests |
| Uploads or external requests | Threat model, file validation, timeout/failure behavior |
| WordPress.org distribution | Plugin Check and built-artifact inspection |
| Performance-sensitive hooks | Query count, duplicate query, response-time, and asset budgets |

## Release artifact

For distributed plugins, test the archive that will ship. Verify that development files are excluded, autoloaders are present, asset builds are current, headers are correct, and activation works from a clean installation.
