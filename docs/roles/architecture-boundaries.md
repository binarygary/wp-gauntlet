# Architecture boundaries

## Risk

Modules become cyclic, presentation code reaches into persistence, domain logic depends on WordPress globals, or a child theme silently takes ownership of behavior that belongs elsewhere.

## Why this inspection exists

Type correctness does not enforce dependency direction. A change can be valid PHP and well tested while making the next change harder and broadening the blast radius of failures.

## Passing evidence

- declared layers or modules depend only in allowed directions;
- forbidden namespaces, globals, or packages do not cross selected boundaries;
- cycles and newly exposed internals are rejected;
- exceptions name the specific dependency and rationale.

## Starting policy

Begin with a few high-value invariants: domain code does not depend on templates, reusable logic does not depend on request globals, and production modules do not import test helpers.

## False confidence

A folder layout is not an architecture policy. Boundaries matter only when a machine can detect violations.
