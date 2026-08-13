# WP Gauntlet specification

This document defines the minimum contract for a conforming WP Gauntlet implementation. The words **must**, **must not**, **should**, and **may** are normative.

## Stable role identifiers

Implementations must use these identifiers when recording results:

| ID | Inspection role |
|---|---|
| `environment` | Reproducible environment |
| `conventions` | Formatting and conventions |
| `static` | Static correctness |
| `unit` | Unit behavior |
| `integration` | WordPress integration |
| `architecture` | Architecture boundaries |
| `complexity` | Complexity and size |
| `acceptance` | Acceptance flows |
| `visual` | Visual regression |
| `accessibility` | Accessibility |
| `security` | Security and supply chain |
| `compatibility` | Compatibility |
| `performance` | Performance budgets |
| `sensitivity` | Test sensitivity |

Tool-specific checks may use subordinate identifiers, but they must roll up to one or more stable role identifiers.

## Repository declaration

A repository adopting WP Gauntlet must declare:

- its repository profile;
- owned source roots and excluded generated/vendor roots;
- required, conditional, advisory, and disabled roles;
- the tool adapter used for each enabled role;
- budgets, baselines, and exception sources;
- supported PHP, WordPress, database, Node, and browser targets as applicable;
- artifact location and retention policy;
- the trust policy for local and CI execution.

The declaration should be machine-readable when an automated runner exists. Until a configuration format is standardized, an implementation-specific configuration is conforming if it preserves this information.

A profile supplies the minimum policy for each role. A repository may strengthen that policy, such as changing `conditional` to `required`, but must not classify a profile-required role as `advisory` or `disabled` and claim conformance. Every conditional role must declare a deterministic trigger before execution.

## Role selection

Every role must be classified as one of:

- **required** — runs and must pass;
- **conditional** — runs when its declared risk trigger matches the change;
- **advisory** — runs and reports but cannot fail the aggregate result;
- **disabled** — intentionally not executed, with a recorded reason.

A conditional role that does not run must emit the selection decision and the inputs used to make it. It must not silently disappear from the result.

A required role with no configured tool is an invalid gauntlet configuration and must fail before inspections begin.

## Role result states

Every enabled role produces exactly one terminal state:

- `passed` — all required policies for the role held;
- `failed` — at least one required policy was violated;
- `error` — the inspection could not produce a valid verdict;
- `not_applicable` — a conditional role’s declared trigger did not match;
- `advisory` — findings were recorded under a non-gating adoption policy.

An interrupted, timed-out, or crashed required inspection is `error`, not `passed` or `not_applicable`.

## Aggregate verdict

The aggregate gauntlet passes only when:

- every required role is `passed`;
- every triggered conditional role is `passed`;
- every untriggered conditional role is `not_applicable` with a selection reason;
- no configuration or environment validation failed.

Advisory findings do not fail the aggregate verdict, but advisory tools that crash still produce an `error` in the evidence.

The process exit status must be zero only for a passing aggregate verdict. All failed, erroneous, or invalid gauntlets must return non-zero.

The aggregate verdict is `passed`, `failed`, or `error`. A required or triggered conditional policy violation produces `failed`. A tool error, invalid configuration, invalid evidence envelope, or environment validation failure produces `error`, including an error from an advisory role. Advisory findings that were produced successfully do not change a passing aggregate verdict.

## Required evidence envelope

Every run must retain or emit an evidence envelope containing at least:

```json
{
  "specification": "wp-gauntlet/v1",
  "source_revision": "immutable revision",
  "gauntlet": {
    "implementation": "runner identity",
    "version": "runner version",
    "configuration_digest": "sha256 digest",
    "baseline_digest": "sha256 digest or null",
    "exceptions_digest": "sha256 digest or null"
  },
  "profile": "plugin",
  "started_at": "timestamp",
  "completed_at": "timestamp",
  "environment": {
    "image_digest": "immutable digest",
    "php": "declared version",
    "wordpress": "declared version"
  },
  "selection": {
    "mode": "full",
    "base_revision": null,
    "head_revision": "immutable revision",
    "rules_digest": "sha256 digest",
    "changed_paths": [],
    "reason": "full, scheduled, release, or change-selected run"
  },
  "roles": [
    {
      "id": "static",
      "policy": "required",
      "state": "passed",
      "tool": "implementation and version",
      "duration_ms": 0,
      "summary": {},
      "artifacts": []
    }
  ],
  "disabled_roles": [],
  "verdict": "passed",
  "verdict_reason": "all gating roles passed",
  "aggregate_error": null
}
```

Implementations may add implementation-specific fields inside an optional top-level `extensions` object. They must not redefine the meaning of required fields or terminal states.

The normative machine-readable contract is the repository's WP evidence JSON Schema together with the semantic rules in this specification. Conformance fixtures demonstrate accepted and rejected envelopes and are inputs to the planned PHP validator. Every stable role identifier must appear exactly once in either `roles` or `disabled_roles`; a disabled role records its reason. A `not_applicable` result must include `selection_reason`. Git revisions use a full 40- or 64-character lowercase hexadecimal object ID. A change-selected run must identify immutable base and head revisions; a full run may set `base_revision` to `null`. An `error` verdict must include a categorized `aggregate_error`; other verdicts set it to `null`. Configuration, selection rules, baselines, and exceptions must be content-addressed so another runner can reconstruct the policy that produced the verdict.

## Inspection requirements

Each tool adapter must:

- identify its tool and version;
- identify the role or roles it fills;
- run against explicit source scope;
- apply committed policy and baselines;
- capture the underlying process exit status;
- translate results without turning tool errors into passes;
- preserve diagnostics needed to reproduce a failure;
- redact credentials and sensitive values;
- report duration.

When one tool fills multiple roles, the implementation must report distinct role verdicts when their policies differ. A Playwright process may produce acceptance, visual, and accessibility evidence, but an accessibility failure must not be hidden inside an aggregate “Playwright passed” label.

## Environment validation

Before role execution, the implementation must validate:

- configuration can be resolved;
- required source roots exist;
- lockfiles and manifests satisfy repository policy;
- the declared toolchain is available;
- required services can be isolated;
- artifact storage is writable;
- secrets required for the selected run are available without being logged.

Failure at this stage is an aggregate error. It must not be reported as a test failure because no valid inspection occurred.

## Baselines and exceptions

Baselines and exceptions must be version-controlled or referenced by immutable identity. Gating execution must not update them.

An exception must satisfy the [exception contract](operations/exceptions.md). Expired or malformed exceptions must fail configuration validation.

## Local and CI equivalence

Local and CI runners may differ in scheduling and artifact transport. They must use equivalent:

- toolchain identity;
- source selection;
- role policy;
- baselines and exceptions;
- service topology;
- result interpretation.

CI may add protected-branch, artifact-retention, or security restrictions. It must not silently weaken inspections that pass locally.

## Conformance claims

An implementation may claim **WP Gauntlet v1 conformance** when it implements this result model and runs every required role selected by its declared profile.

A repository may claim **WP Gauntlet protected** only when its default branch requires the aggregate CI verdict and prevents untrusted code from bypassing or modifying the gauntlet without review.
