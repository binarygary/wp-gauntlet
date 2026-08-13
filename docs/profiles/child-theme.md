# Child-theme profile

## What the repository owns

A child theme modifies a parent theme’s templates, styles, hooks, and behavior. Its main risk is compatibility with the parent theme and accidental regressions outside the apparently small override.

## Required core

- reproducible environment with a pinned parent-theme version;
- formatting and conventions for owned PHP, CSS, JavaScript, and templates;
- complexity and size budgets;
- acceptance, visual, and accessibility checks for every overridden surface;
- security and dependency checks;
- compatibility tests against the supported parent-theme range.

Static analysis, unit tests, and WordPress integration become required when the child theme contains meaningful PHP or JavaScript behavior rather than declarative styles and templates.

## Parent-theme compatibility

Test at least:

- the minimum supported parent version;
- the current pinned production version;
- the newest supported version before release.

Record intentional template overrides and detect when the parent changes the corresponding template. A passing screenshot on one route is not enough to establish parent compatibility.
