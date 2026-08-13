# Budgets and baselines

## Budget types

WP Gauntlet recognizes four useful policy shapes:

- **Invariant** — zero violations, such as committed secrets or invalid syntax.
- **Absolute budget** — a value must remain below a ceiling, such as function complexity.
- **Differential budget** — the change may not introduce new violations or regress a metric.
- **Coverage budget** — selected capabilities, flows, environments, or code must be represented.

## Defaults are a starting point

Repository owners should tune budgets using risk and current evidence. Do not weaken a budget merely because the first run fails. First classify the failures:

- real defect;
- legacy debt;
- false positive or unsupported pattern;
- generated/vendor code incorrectly included;
- policy unsuitable for the repository shape.

## Baseline rules

A baseline is permitted when immediate remediation would make adoption impractical. It must:

- contain only findings that existed before enforcement;
- identify findings as narrowly as the tool permits;
- be committed and reviewable;
- fail when new findings appear;
- shrink when debt is fixed;
- never be regenerated automatically in a gating run.

## Changed-code ratchet

For complexity, static analysis, conventions, and coverage:

1. Existing debt may remain unchanged.
2. Changed code may not add debt.
3. A touched legacy violation may not worsen.
4. New modules meet the current target, not the historical baseline.

## Pull-request size

Size is a risk signal, not a productivity score. Large generated updates, mechanical renames, and new fixtures should be classified separately from hand-written behavioral change. A scope exception explains why the change cannot be split while preserving safe delivery.
