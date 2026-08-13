# Security and supply chain

## Risk

The change exposes secrets, introduces vulnerable dependencies, mishandles WordPress capabilities or nonces, trusts unsanitized input, emits unescaped output, or constructs unsafe database queries.

## Why this inspection exists

Security failures often look like valid functionality. They require adversarial rules and dependency intelligence that ordinary unit tests and formatters do not provide.

## Passing evidence

- no committed secrets in the inspected history or change;
- no unapproved known vulnerability at or above the configured severity;
- WordPress security rules inspect sanitization, escaping, capability checks, nonces, and SQL preparation;
- dependency manifests and lockfiles agree;
- the self-hosted CI trust policy prevents untrusted code from reaching privileged infrastructure.

## Starting policy

Fail exposed secrets and high/critical production dependency advisories. Fail new high-confidence WordPress security-rule violations. Triage lower-severity findings with an owned, expiring exception.

## False confidence

Dependency scanning does not find application authorization bugs. Static rules do not replace threat modeling for authentication, payments, uploads, REST endpoints, or cross-tenant data.
