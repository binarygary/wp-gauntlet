# Behat and Gherkin

## Roles filled

- Human-readable description of acceptance behavior.
- Executable acceptance steps when bound to a runtime driver.

## When it helps

Gherkin is valuable when product owners, testers, and developers actively collaborate on examples using shared domain language. It can make rules and scenarios reviewable before implementation.

## When it does not help

If developers merely translate test code into `Given`, `When`, and `Then`, Gherkin adds indirection without improving shared understanding. Playwright tests can be behavior-driven without Gherkin.

## Recommended policy

- Keep scenarios focused on observable behavior.
- Avoid UI mechanics in feature language.
- Reuse domain-level steps sparingly; do not build an opaque step-definition programming language.
- Bind scenarios to Playwright or another real execution layer when browser evidence is required.

## References

- [Behat documentation](https://docs.behat.org/)
- [Gherkin reference](https://cucumber.io/docs/gherkin/reference/)
