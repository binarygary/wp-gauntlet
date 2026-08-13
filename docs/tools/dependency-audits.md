# Composer audit and npm audit

## Roles filled

- Known-vulnerability detection for locked PHP and Node dependencies.
- Abandoned-package and dependency-health signals where available.

## Recommended use

- Audit the resolved lockfile, not only manifest constraints.
- Fail high and critical production advisories by default.
- Triage development-only findings according to whether the affected code runs in CI or build infrastructure.
- Record advisory identifiers in time-limited exceptions.
- Keep manifests and lockfiles synchronized.

## Limits

Advisory databases lag undisclosed vulnerabilities and do not evaluate repository-owned code. Audit output is one supply-chain signal, not a security verdict.

## References

- [Composer audit](https://getcomposer.org/doc/03-cli.md#audit)
- [npm audit](https://docs.npmjs.com/cli/commands/npm-audit)
