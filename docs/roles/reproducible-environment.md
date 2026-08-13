# Reproducible environment

## Risk

The gauntlet can pass on one machine and fail elsewhere because PHP extensions, browser binaries, WordPress versions, operating-system packages, or tool versions differ.

## Why this inspection exists

Every other result depends on its environment. Without a reproducible toolchain, a green result cannot be compared with yesterday’s result or reproduced after a failure.

Lockfiles are necessary but incomplete. They do not pin the operating system, PHP extensions, database engine, browser executables, or WordPress runtime.

## Passing evidence

- immutable source revision;
- dependency lockfiles used without opportunistic updates;
- pinned container image digest or equivalent immutable environment identifier;
- explicit PHP, Node, database, WordPress, and browser versions;
- a clean environment can execute the gauntlet without undocumented host dependencies.

## Starting policy

Fail when a required lockfile is stale, a mutable image tag is used for a gating job, or the runtime differs from the declared support target.

## False confidence

“It runs in Docker” is not sufficient if the base image is unpinned, dependencies update during execution, or host-mounted tools leak into the result.
