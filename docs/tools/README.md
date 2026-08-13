# Tool map

Tools implement inspection roles. A repository may substitute another tool if it produces equivalent evidence and enforces the same policy.

| Tool | Primary roles | Typical scope |
|---|---|---|
| [Docker](docker.md) | Reproducible environment | Entire gauntlet runtime |
| [Composer](composer.md) | Reproducible environment, security and supply chain | PHP dependencies and scripts |
| [PHPCS](phpcs.md) | Formatting and conventions, security and supply chain | PHP source |
| [PHPStan](phpstan.md) | Static correctness | PHP source and WordPress APIs |
| [PHPUnit](phpunit.md) | Unit behavior, WordPress integration | PHP behavior |
| [Jest](jest.md) | Unit behavior | JavaScript behavior |
| [WP-CLI and wp-env](wordpress-environment.md) | WordPress integration, compatibility | Disposable WordPress installations |
| [Deptrac and PHPStan rules](architecture.md) | Architecture boundaries | PHP namespaces, modules, and dependency direction |
| [PHPMD](phpmd.md) | Complexity and size | PHP metrics and design rules |
| [Playwright](playwright.md) | Acceptance, visual regression | Browser-visible behavior |
| [axe-core](axe.md) | Accessibility | Rendered page states |
| [Gitleaks](gitleaks.md) | Security | Secrets in source history/change |
| [Composer and npm audit](dependency-audits.md) | Security and supply chain | Locked dependencies |
| [Plugin Check](plugin-check.md) | Conventions, compatibility, security | Distributed WordPress plugins |
| [Infection](infection.md) | Test sensitivity | PHP tests and runtime code |
| [Lighthouse](lighthouse.md) | Performance, accessibility | Browser page measurements |
| [Behat and Gherkin](behat-gherkin.md) | Acceptance flows (description only) | Optional behavior vocabulary |

## Selection rules

1. Select roles before tools.
2. Prefer tools already native to the repository’s dependency ecosystem.
3. Pin tool versions and execute them inside the reproducible environment.
4. Require machine-readable output for CI aggregation when the tool supports it.
5. Do not count two wrappers around the same underlying engine as independent evidence.
6. Record explicit exclusions and baselines in version control.
