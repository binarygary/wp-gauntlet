# PHPMD

## Roles filled

- Cyclomatic and NPath complexity.
- Function, class, and file size.
- Selected design and unused-code heuristics.

## Recommended use

- Commit a custom ruleset rather than accepting every bundled rule unchanged.
- Start with code-size metrics and a small number of high-confidence design rules.
- Apply strict ceilings to new code and a ratchet to legacy code.
- Exclude generated files, vendor code, declarative data, and fixtures explicitly.
- Emit a machine-readable report for CI aggregation.

## Suggested initial thresholds

Use the [complexity and size role](../roles/complexity-and-size.md) as the policy source. Tool configuration should implement those budgets rather than invent a second set.

## Limits

PHPMD metrics identify code worth examining. They do not determine whether a design is correct, and some bundled heuristics may be a poor fit for WordPress callbacks or framework entry points.

## Reference

- [PHPMD code-size rules](https://phpmd.org/rules/codesize.html)
