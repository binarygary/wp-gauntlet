# PHPUnit

## Roles filled

- Unit behavior.
- WordPress integration behavior.
- Coverage evidence.

## Recommended use

Maintain distinct suites:

- **Unit** tests do not boot WordPress and target isolated rules.
- **Integration** tests boot the WordPress test library and exercise hooks, APIs, and persistence.

Fail on warnings, risky tests, and unexpected deprecations according to the repository’s support policy. Keep test databases disposable. Generate coverage with PCOV or Xdebug only when coverage evidence is required; leave it disabled for fast feedback.

## WordPress considerations

`WP_UnitTestCase` provides factories and WordPress-specific helpers but creates integration tests, even when WordPress documentation calls them unit tests. Name suites by what they actually isolate.

## References

- [PHPUnit documentation](https://docs.phpunit.de/)
- [WP-CLI test scaffolding](https://developer.wordpress.org/cli/commands/scaffold/)
