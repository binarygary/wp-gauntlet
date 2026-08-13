# WP Gauntlet

WP Gauntlet is a specification for deciding whether a WordPress change is safe to ship.

It is designed for AI-generated and human-written code alike. The gauntlet does not ask a reviewer to establish correctness by reading every line. It asks the change to survive a repeatable set of inspections that produce evidence.

This repository defines two separate things:

- **Roles** explain why an inspection exists, what risk it controls, and what a passing result means.
- **Tools** describe implementations that can fill one or more roles.

Tools are replaceable. Roles are the contract.

## Start here

1. Read the [operating model](docs/operating-model.md).
2. Read the normative [gauntlet specification](docs/specification.md).
3. Select a [repository profile](docs/profiles/README.md).
4. Choose tools using the [role-to-tool map](docs/tools/README.md).
5. Set initial [budgets and baselines](docs/operations/budgets-and-baselines.md).
6. Run the same gauntlet [locally](docs/operations/local-docker.md) and in [CI](docs/operations/ci-and-self-hosted-runners.md).

The [WP evidence schema](schemas/wp-gauntlet-evidence.schema.json) and [conformance fixtures](fixtures/README.md) define the machine-readable contract for a future implementation. A PHP CLI and CI workflow that execute this contract are planned follow-up work.

## Inspection roles

| Role | Question it answers |
|---|---|
| [Reproducible environment](docs/roles/reproducible-environment.md) | Did every inspection run against a known toolchain and WordPress environment? |
| [Formatting and conventions](docs/roles/formatting-and-conventions.md) | Does the change follow deterministic syntax and project conventions? |
| [Static correctness](docs/roles/static-correctness.md) | Can invalid types, calls, and data flows be rejected without executing the code? |
| [Unit behavior](docs/roles/unit-behavior.md) | Do isolated business rules behave correctly? |
| [WordPress integration](docs/roles/wordpress-integration.md) | Does the code behave correctly with WordPress hooks, APIs, and persistence? |
| [Architecture boundaries](docs/roles/architecture-boundaries.md) | Does the change preserve intended dependency direction and module boundaries? |
| [Complexity and size](docs/roles/complexity-and-size.md) | Has the change become too difficult to reason about safely? |
| [Acceptance flows](docs/roles/acceptance-flows.md) | Can a user complete the critical behavior through a real browser? |
| [Visual regression](docs/roles/visual-regression.md) | Did rendered output change unexpectedly? |
| [Accessibility](docs/roles/accessibility.md) | Did the change introduce automatically detectable access barriers? |
| [Security and supply chain](docs/roles/security-and-supply-chain.md) | Did the change introduce known vulnerabilities, secrets, or unsafe patterns? |
| [Compatibility](docs/roles/compatibility.md) | Does the code work across its declared WordPress, PHP, and browser support range? |
| [Performance budgets](docs/roles/performance-budgets.md) | Did the change exceed an agreed runtime or asset-cost ceiling? |
| [Test sensitivity](docs/roles/test-sensitivity.md) | Would the test suite fail if important behavior were subtly broken? |

## What this repository is not

- It is not yet a CLI implementation.
- It does not require every repository to use every tool.
- It does not treat code coverage, formatting, or snapshots as proof by themselves.
- It does not replace threat modeling, exploratory testing, or human product judgment.

The intended future runner is described in [the orchestration decision](docs/decisions/0001-orchestration-boundary.md).

WP Gauntlet is available under the [MIT License](LICENSE).
