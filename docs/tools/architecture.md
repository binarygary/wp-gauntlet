# Deptrac and PHPStan architecture rules

## Roles filled

- Architecture boundaries.

## Recommended use

- Express allowed dependency direction between declared namespaces, modules, or packages with Deptrac layers.
- Use PHPStan custom rules when the boundary depends on WordPress-specific calls, hooks, globals, or repository conventions rather than namespace imports alone.
- Scope analysis to owned source and exclude generated, vendored, fixture, and build output explicitly.
- Commit the policy and baseline. New violations fail; an existing baseline may only stay level or shrink.
- Emit machine-readable violations containing the source, target, boundary rule, and policy identity.

Small repositories with no meaningful internal boundary may classify this role as `not_applicable` only when their profile marks it conditional and the evidence records why the trigger did not match.

## Limits

Dependency rules do not prove runtime behavior, authorization, or hook correctness. Dynamic WordPress registration and string-based callbacks may require focused PHPStan rules or integration tests.

## References

- [Deptrac documentation](https://deptrac.github.io/deptrac/)
- [PHPStan custom rules](https://phpstan.org/developing-extensions/rules)
