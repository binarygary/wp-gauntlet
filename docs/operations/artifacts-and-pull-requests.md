# Artifacts and pull requests

## What belongs on the pull request

The pull request should show a compact check result for each required role. It should not require someone to download an archive to learn whether the gauntlet passed.

Useful summary fields include:

- gauntlet version and environment digest;
- source revision;
- roles passed, failed, errored, `not_applicable`, or advisory;
- test/assertion counts and duration;
- coverage and mutation scores;
- budget values and limits;
- the trigger inputs and reason any conditional role was `not_applicable`;
- links to retained artifacts.

## What belongs in artifacts

Retain detailed evidence when it aids diagnosis or review:

- JUnit test results;
- coverage reports;
- SARIF or equivalent static/security findings;
- Playwright traces, screenshots, and video on failure;
- expected, actual, and diff images for visual regression;
- accessibility violation details;
- performance reports;
- environment manifest and timing data.

## Retention

Successful routine artifacts may have short retention. Release, baseline-change, security, and failed-run evidence may need longer retention. Define the policy rather than accepting platform defaults accidentally.

## Local runs

Local runs write the same artifact shapes to disk. They do not upload or comment on a pull request unless explicitly asked and authenticated.
