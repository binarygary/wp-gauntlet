# Contributing

Contributions should strengthen the gauntlet’s inspection contract rather than merely add another tool.

## Adding or changing a role

Explain:

- the failure risk;
- why existing roles do not cover it;
- the minimum passing evidence;
- a reasonable starting policy;
- common false confidence.

Update the role index, tool map, and relevant repository profiles.

## Adding a tool

Explain:

- which existing roles it fills;
- where it is strong;
- what it cannot establish;
- the required configuration or evidence contract;
- its authoritative documentation.

Do not create a new inspection role merely because a tool has a feature.

## Documentation style

- Write for a WordPress engineer arriving without prior conversation context.
- Prefer durable behaviors and invariants over version-specific tutorials.
- Use exact policy and result language: required, conditional, advisory, disabled, passed, failed, error, and `not_applicable`.
- Keep examples small and label suggested defaults as starting points.
- Link to primary project documentation.

Until the planned PHP validator is available, review changes to the evidence schema and conformance fixtures together. A schema change must include a representative valid envelope and a targeted rejection case when it adds or changes a constraint.
