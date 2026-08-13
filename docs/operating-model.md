# Operating model

## The proposition

A code review is a useful design conversation, but it is a weak way to establish that a large or AI-generated change is correct. Reviewers tire, diffs hide interactions, and plausible code can be wrong in ways that are expensive to simulate mentally.

WP Gauntlet shifts the burden of proof. A change must produce evidence across independent inspection roles before it is considered shippable.

The goal is not “no one found a problem.” The goal is “the change survived checks chosen to expose the failures we care about.”

## The contract

Every enabled inspection has five required properties:

1. **Risk** — the failure it is intended to expose.
2. **Scope** — the code, behavior, environments, or pages it inspects.
3. **Policy** — the threshold or invariant that determines pass or fail.
4. **Evidence** — a machine-readable result plus useful diagnostics.
5. **Ownership** — who may approve a baseline or policy exception.

An inspection without an explicit policy is information, not a gate.

## Execution layers

The gauntlet is ordered from fast, deterministic feedback to slower, environment-dependent evidence:

1. Source hygiene and formatting.
2. Static correctness and architecture checks.
3. Unit behavior.
4. WordPress integration behavior.
5. Complexity, size, security, and compatibility policies.
6. Browser acceptance, accessibility, and visual regression.
7. Performance budgets and test-sensitivity analysis according to profile policy.

Fast failures should stop work early. Independent expensive inspections should run in parallel when capacity permits.

## Required, conditional, and advisory inspections

Not every role applies equally to every repository.

- **Required** inspections fail the gauntlet for every change in scope.
- **Conditional** inspections run when affected paths or capabilities change.
- **Advisory** inspections report debt while a repository is adopting a stricter policy.
- **Disabled** inspections do not run and record why they do not apply.

Conditional does not mean optional. It means the trigger is defined by risk. A CSS change may require visual regression but not a database migration cycle. A REST endpoint change may require integration and security checks but no screenshot update.

## Evidence over ceremony

The gauntlet should emit a concise verdict and retain deeper evidence:

- a summary of roles that passed, failed, errored, were `not_applicable`, or were advisory;
- test and assertion counts;
- coverage and mutation scores when enabled;
- budget violations with current and allowed values;
- browser traces and screenshots for failed acceptance flows;
- visual diffs for changed snapshots;
- static-analysis and security reports in machine-readable formats;
- the toolchain image digest and source revision.

The same evidence should be available locally and in CI. A screenshot pasted into a pull request may aid review, but it must not be the only durable record.

## Exceptions

Exceptions are explicit, narrow, owned, and expiring.

A valid exception records:

- the precise rule, path, or metric being exempted;
- the current value and allowed value;
- why remediation is unsafe or disproportionate now;
- the owner;
- an expiry date or removal condition.

New code must not silently inherit legacy exceptions. Baselines are debt ledgers, not permanent amnesty.

## Relationship to human review

The gauntlet answers whether known, automatable constraints hold. Humans still decide whether the change solves the right problem, expresses a sound design, communicates clearly, and creates acceptable product or operational tradeoffs.

Passing the gauntlet makes review higher leverage. It does not make judgment unnecessary.
