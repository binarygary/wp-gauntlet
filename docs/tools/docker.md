# Docker

## Roles filled

- Reproducible environment.
- Local/CI parity.
- Isolation for WordPress, database, browsers, and analysis tools.

## Why use it

Docker can package PHP extensions, Composer, Node, browser binaries, WP-CLI, and operating-system libraries that lockfiles do not control. The same image can run on a developer laptop and a self-hosted CI runner.

## Required policy

- Pin base images by digest for gating jobs.
- Version the gauntlet image as a unit.
- Keep dependency installation deterministic.
- Run each job on an isolated network and avoid fixed host ports unless the host itself needs access.
- Record the final image digest in evidence.
- Do not bake repository secrets into layers.

## Limits

Docker does not guarantee identical CPU scheduling, filesystem performance, or browser rendering across host architectures. It also does not make unsafe self-hosted execution safe.

## Reference

- [Docker documentation](https://docs.docker.com/)
