# Composer

## Roles filled

- Reproducible PHP dependency graph.
- Standard entry point for PHP inspections.
- Dependency advisory and platform-constraint checks.

## Recommended use

- Commit `composer.lock` for applications, plugins, and themes whose gauntlet installs a concrete toolchain.
- Install with scripts and interaction policy chosen explicitly.
- Validate the manifest and lockfile before tests.
- Define stable script names such as `format:check`, `analyse`, `test:unit`, and `test:integration`.
- Treat platform requirements and PHP extensions as part of the declared environment.

## Limits

Composer pins PHP packages, not the PHP runtime, extensions, database, operating-system libraries, or browsers.

## Reference

- [Composer documentation](https://getcomposer.org/doc/)
