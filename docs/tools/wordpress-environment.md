# WP-CLI and wp-env

## Roles filled

- Disposable WordPress integration environment.
- Fixture creation and lifecycle automation.
- WordPress/PHP compatibility execution.

## WP-CLI

WP-CLI is the stable automation surface for installing WordPress, activating components, importing fixtures, creating users, flushing rewrites, and validating runtime state. It is useful regardless of whether the outer gauntlet runner is written in PHP, Node, or shell.

## wp-env

`@wordpress/env` provides a WordPress development and test environment backed by Docker. It is a strong fit for block, plugin, and theme repositories already using the WordPress Node toolchain.

## Required policy

- Pin WordPress and PHP targets.
- Make setup idempotent.
- Use disposable databases or unique database names.
- Record activated plugins and themes.
- Seed deterministic fixtures.
- Never assume a developer’s existing local WordPress installation is clean.

## Limits

Environment provisioning is not an inspection by itself. It enables integration, acceptance, visual, accessibility, and compatibility evidence.

## References

- [WP-CLI](https://wordpress.org/cli/)
- [wp-env package](https://developer.wordpress.org/block-editor/reference-guides/packages/packages-env/)
