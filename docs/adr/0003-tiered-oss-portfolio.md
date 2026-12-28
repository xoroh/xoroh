# ADR-003: Tiered Open-Source Portfolio Model

- **Status:** accepted (2026-12-28)
- **Deciders:** Xoroh org owners
- **Scope:** `xoroh/xoroh` and all current and future public Xoroh open-source repositories

## Context

Each early public project (`kern`, `axis`, `atlas`) was initialized as its own
monorepo. That isolation works well for flagship platforms with independent
stacks, roadmaps and multi-package surfaces, but forces unnecessary monorepo
boilerplate onto standalone single-package tools and creates repository sprawl
for small reusable utilities.

## Decision

Organize public Xoroh open-source projects into three shapes:

1. **Governance hub (`xoroh/xoroh`)** — non-runtime standards, templates,
   governance and `projects.json`.
2. **Standalone repositories** — one repository per major project (e.g. `kern`,
   `axis`, `atlas`) or standalone tool that needs its own brand, release
   cadence, license or maintainer team. Standalone repositories choose either
   the `monorepo` profile or the lightweight `single-package` profile.
3. **On-demand ecosystem buckets (`ecosystem-bucket` profile)** — small
   reusable libraries sharing a single language/toolchain (e.g. a Bun/TypeScript
   workspace or a Cargo workspace) are grouped into one bucket repository per
   ecosystem, created only when real packages exist.

Published package names (`@xoroh/*`, `xoroh-*`) remain repository-independent.
When a package inside a bucket grows into a standalone project, it graduates to
its own standalone repository while keeping the same published package name.

Public repositories always run CI on GitHub-hosted runners (never private
self-hosted runners) and enforce automated public hygiene checks so internal
infrastructure references or misplaced scratch plans cannot land in public
history.

## Alternatives considered

- **One monorepo per open-source project:** Rejected as a blanket default due
  to CI, Dependabot and governance overhead for small packages.
- **Single polyglot open-source monorepo:** Rejected because it couples
  unrelated toolchains, release lifecycles, licenses and issue trackers.

## Consequences

- `docs/standards/repository-profiles.md` adds `single-package` and
  `ecosystem-bucket` profiles alongside `monorepo`.
- `docs/standards/universal-baseline.md` adds GitHub-hosted runner, grouped
  Dependabot and public-hygiene requirements.
- Empty bucket repositories are never pre-created speculatively.
