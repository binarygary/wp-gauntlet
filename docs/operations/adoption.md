# Adoption sequence

Adopt the gauntlet in vertical slices that produce trustworthy evidence early.

## Phase 1: Reproduce and observe

- Pin the containerized toolchain.
- Discover repository shape and source boundaries.
- Run formatting, conventions, static analysis, and existing tests.
- Publish evidence without changing thresholds automatically.

## Phase 2: Stop new debt

- Baseline legitimate legacy findings.
- Fail new formatting, static-analysis, secret, dependency, and complexity violations.
- Require tests for new behavior and bug fixes.
- Add pull-request size policy.

## Phase 3: Exercise WordPress

- Provision disposable WordPress and database services.
- Add component integration tests.
- Test activation, migration, deactivation, and uninstall behavior where relevant.
- Add compatibility edges.

## Phase 4: Exercise users

- Add a small set of critical Playwright acceptance flows.
- Add visual snapshots for stable, valuable states.
- Add automated accessibility scans and manual release checks.
- Retain traces and visual diffs.

## Phase 5: Raise confidence

- Add performance budgets where measurements are stable.
- Add mutation testing to important pure modules.
- Tighten baselines and complexity ceilings.
- Parallelize expensive independent roles.

## Adoption rule

Do not enable a flaky gate and teach the team to ignore red builds. A new gate begins advisory, proves stable on representative changes, then becomes required with an owner and exception process.
