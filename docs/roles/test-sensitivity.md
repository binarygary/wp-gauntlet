# Test sensitivity

## Risk

Tests execute many lines and report high coverage but fail to detect meaningful defects.

## Why this inspection exists

Coverage measures execution, not assertion quality. Mutation testing changes program behavior in small ways and checks whether the suite notices. Surviving mutations reveal weak assertions, unreachable conditions, or code whose intended behavior is unclear.

## Passing evidence

- a mutation score is reported for selected stable modules;
- escaped mutations are inspectable and classified;
- equivalent or irrelevant mutations are excluded narrowly;
- the score does not regress on changed code.

## Starting policy

Run mutation testing on pure domain modules or as a scheduled/advisory job before making it a universal PR gate. Ratchet the mutation score as useful tests are added.

## False confidence

A high mutation score can reward implementation-coupled tests. Mutation testing evaluates sensitivity, not product correctness or integration coverage.
