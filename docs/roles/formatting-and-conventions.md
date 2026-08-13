# Formatting and conventions

## Risk

Inconsistent syntax obscures meaningful changes, creates avoidable merge conflicts, and permits WordPress-specific correctness conventions to drift.

## Why this inspection exists

Formatting is not correctness, but deterministic source shape removes noise from every later inspection. WordPress conventions also include rules with safety consequences, such as escaping output, sanitizing input, preparing SQL, and using appropriate naming or documentation patterns.

## Passing evidence

- formatters report no diff;
- configured coding-standard rules report no violations;
- generated and third-party paths are excluded explicitly rather than accidentally.

## Starting policy

Auto-fix deterministic formatting locally. Fail CI when committed source would be changed or when non-fixable coding-standard violations remain.

## False confidence

A formatted SQL injection is still a SQL injection. This role cannot replace static analysis, security analysis, or tests.
