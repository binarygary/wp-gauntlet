# Performance budgets

## Risk

A functionally correct change makes the admin, front end, REST API, database, or asset bundle materially slower or heavier.

## Why this inspection exists

Performance regressions are rarely syntax errors. They emerge from cumulative queries, blocking scripts, layout instability, excessive assets, or slower critical paths. A budget turns “keep it fast” into a falsifiable constraint.

## Passing evidence

- selected page, API, query, or asset metrics are recorded under a controlled environment;
- current values are compared with absolute ceilings or a statistically meaningful baseline;
- large regressions include traces, query data, or bundle attribution;
- noisy measurements are repeated and summarized rather than treated as exact.

## Starting policy

Begin with deterministic budgets: JavaScript/CSS bytes, database query count, duplicate queries, and server response time for controlled fixtures. Add browser performance metrics once the environment is stable enough to distinguish signal from noise.

## False confidence

Laboratory measurements are not field performance. They catch regressions; they do not describe every user’s experience.
