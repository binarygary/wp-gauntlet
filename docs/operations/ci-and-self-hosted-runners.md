# CI and self-hosted runners

## CI is required

Local evidence improves iteration but is not sufficient for a shared repository. CI binds the result to an immutable commit, applies protected-branch policy, and stores evidence where collaborators can inspect it.

## Self-hosted execution

GitHub Actions may remain the orchestration plane while jobs execute on self-hosted machines. The runner does not need inbound public access; it connects outbound to GitHub over HTTPS.

## Security boundary

Self-hosted runners execute repository code with access to the runner environment. Therefore:

- do not run untrusted fork pull-request code on a persistent privileged runner;
- restrict which repositories and workflows can target the runner;
- minimize token permissions;
- use environments and manual approval for secrets or deployment authority;
- isolate runner workspaces and service networks;
- assume a malicious job can attack other jobs sharing the same host or Docker daemon;
- prefer ephemeral runners for untrusted or high-risk workloads.

## Parallel runners

Each registered runner accepts one job at a time. Multiple runner services can share a sufficiently sized Linux VM and Docker daemon for trusted repositories. Every service requires a unique registration, operating-system account, installation directory, and work directory.

Shared Docker requires collision-free jobs:

- avoid fixed host ports when service-container DNS is sufficient;
- use runner/job-scoped container names and networks;
- treat destructive global Docker cleanup as unsafe;
- measure combined CPU, memory, disk, and I/O under real concurrent suites.

## Persistence and recovery

Runner services and the VM should start automatically after reboot. The operations check must confirm:

- both the VM and runner services are enabled;
- all expected runners appear online and idle in GitHub;
- Docker is available to the runner accounts;
- disk and cache growth remain within policy;
- a smoke job can start a container and publish an artifact.

## Toolchain image

Publish a versioned CI image containing the expensive stable layer: PHP, extensions, Composer, Node, Playwright browsers, WP-CLI, and native libraries. Pin jobs to its digest. Rebuild it deliberately when toolchain inputs change.
