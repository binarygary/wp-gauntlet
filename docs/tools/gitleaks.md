# Gitleaks

## Roles filled

- Secret detection in commits, files, and pull-request changes.

## Recommended use

- Scan the relevant Git history for protected branches and releases.
- Scan the proposed change for fast pull-request feedback.
- Redact detected values from logs.
- Treat allowlist entries as reviewed exceptions with narrow paths or fingerprints.
- Rotate a credential even if it is later removed from Git history.

## Limits

Pattern-based scanning cannot prove that a repository contains no secrets. It also does not detect authorization or application security defects.

## Reference

- [Gitleaks](https://github.com/gitleaks/gitleaks)
