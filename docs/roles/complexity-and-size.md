# Complexity and size

## Risk

A change remains technically correct but becomes too difficult for humans or automated agents to reason about safely.

## Why this inspection exists

Cyclomatic complexity estimates the number of independent control-flow paths. NPath complexity estimates the combinations of paths. File, class, function, and pull-request size identify concentration and review risk. These are imperfect measures, but sharp increases often reveal mixed responsibilities or missing abstractions.

Complexity and size are budgets, not style preferences. Their purpose is to trigger a design conversation before code becomes an opaque maintenance liability.

## Passing evidence

- no new function exceeds the configured complexity ceiling;
- no changed module exceeds its size ceiling without an approved exception;
- the pull request remains within file and line-change budgets or carries a written scope exception;
- legacy violations do not increase.

## Suggested starting budgets

| Metric | Advisory | Fail new code |
|---|---:|---:|
| Cyclomatic complexity per function | 8 | 12 |
| NPath complexity per function | 100 | 200 |
| Function length | 40 lines | 60 lines |
| Class length | 400 lines | 600 lines |
| Source file length | 500 lines | 800 lines |
| Pull request files changed | 20 | 35 |
| Pull request changed lines | 500 | 1,000 |

These are starting points, not universal truths. Generated code, declarative configuration, templates, and test data need separate policies.

## Ratchet policy

Existing violations may be baselined, but changed code must not make them worse. A repository should periodically lower budgets or remove baseline entries as design improves.

## False confidence

Low complexity can describe code that is wrong, duplicated, or poorly named. High complexity can be justified at protocol or parser boundaries. Metrics locate inspection targets; they do not make design decisions.
