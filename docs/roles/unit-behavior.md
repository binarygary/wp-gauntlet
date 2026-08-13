# Unit behavior

## Risk

Pure calculations, transformations, validation rules, and state transitions produce incorrect results at important boundaries.

## Why this inspection exists

Unit tests provide fast, specific feedback and make business rules executable. They are especially valuable for extracting logic from WordPress callbacks into small components that can be exercised without booting WordPress.

## Passing evidence

- deterministic tests pass without network access or a shared WordPress database;
- important normal, boundary, and error cases are represented;
- failures identify the rule that broke;
- coverage policy applies to meaningful runtime code, not generated or vendor code.

## Starting policy

Require tests for new domain rules and bug fixes. Use coverage as a missing-test signal, with a repository floor and a stricter changed-code expectation where practical.

## False confidence

Mocking WordPress functions can verify interactions while concealing incorrect assumptions about real WordPress behavior. Those assumptions belong in integration tests.
