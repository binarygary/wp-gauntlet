# axe-core

## Roles filled

- Automated accessibility analysis of rendered states.

## Recommended use

- Integrate `@axe-core/playwright` with acceptance flows.
- Scan after the page reaches each meaningful state, including menus, dialogs, validation errors, and dynamically loaded content.
- Fail new serious and critical violations.
- Keep rule exclusions narrow and documented.
- Include violation details in CI artifacts.

## Limits

Automated analysis detects only part of accessibility conformance. It cannot judge content quality, logical focus order in every workflow, or real assistive-technology usability.

## References

- [axe-core](https://github.com/dequelabs/axe-core)
- [Playwright accessibility testing](https://playwright.dev/docs/accessibility-testing)
