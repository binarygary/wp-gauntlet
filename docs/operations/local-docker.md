# Local Docker execution

## Goal

A developer or agent can run the same gauntlet used by CI without installing the project’s PHP, Node, browser, database, and analysis toolchain directly on the host.

## Runner behavior

The local entry point should:

1. Resolve the repository profile and configuration.
2. Pull or build the pinned gauntlet image.
3. Mount source read-only where possible and use dedicated writable volumes for caches and artifacts.
4. Start isolated WordPress and database services when required.
5. Execute selected roles in dependency order and parallelize independent roles.
6. Write artifacts to a predictable local directory.
7. Return a non-zero status when a required role fails.
8. Tear down services without deleting reusable dependency caches.

## Host requirements

The intended minimum host contract is Docker with Compose support. The future convenience CLI may depend on Docker, but the underlying container commands remain inspectable and runnable without the CLI.

## Repository mounting

Plugins, themes, child themes, and full `wp-content` repositories mount at different WordPress destinations. The selected profile determines the mount plan; callers should not have to rearrange repository contents to match a single assumed layout.

## Caching

Cache by inputs that affect correctness:

- gauntlet image digest;
- dependency lockfile hash;
- PHP and Node runtime versions;
- browser/tool versions where not already fixed by the image.

Do not cache mutable WordPress databases between gating runs. Seed them from deterministic fixtures.
