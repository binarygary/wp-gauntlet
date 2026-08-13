# Exceptions

## Required fields

Every gauntlet exception records:

- inspection role and tool rule;
- exact scope;
- observed value or finding;
- allowed value, if numeric;
- rationale;
- owner;
- creation date;
- expiry date or removal condition;
- tracking issue when remediation is deferred.

## Invalid exceptions

The following are not acceptable:

- ignoring an entire source tree because one rule is noisy;
- automatically accepting screenshots;
- regenerating a static-analysis baseline in CI;
- retrying a flaky test until green without reporting retries;
- disabling a security finding without recording the advisory or threat;
- permanent “temporary” pull-request labels with no rationale.

## Review policy

Exceptions are reviewed like code. Changes that broaden scope, raise a ceiling, remove an expiry, or add findings require explicit approval from the role’s owner.
