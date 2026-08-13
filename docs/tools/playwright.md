# Playwright

## Roles filled

- Browser acceptance flows.
- Visual regression.
- Browser compatibility sampling.
- Accessibility integration through axe-core.

## Recommended use

- Model critical user journeys, not implementation details.
- Prefer role, label, text, and test-id locators over fragile CSS structure.
- Create authenticated state and data deterministically.
- Retain traces, screenshots, video when useful, browser console output, and server logs on failure.
- Keep retry counts visible and fail persistently flaky tests.
- Use screenshot assertions for selected stable states rather than every page.

## Relationship to BDD

Playwright is the execution engine. Gherkin may describe the behavior in business language, but it adds value only when stakeholders use that vocabulary. It is not required for behavior-driven tests.

## WordPress considerations

Acceptance flows should cover both public and administrative surfaces when the component owns them. Use WP-CLI or application APIs to arrange state; avoid slow UI setup when setup itself is not under test.

## References

- [Playwright documentation](https://playwright.dev/docs/intro)
- [Playwright locators](https://playwright.dev/docs/locators)
- [Playwright visual comparisons](https://playwright.dev/docs/test-snapshots)
