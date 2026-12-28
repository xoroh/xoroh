# Repository-Type Profiles

Additional standards on top of `universal-baseline.md`. A repository adopts
the universal baseline plus each profile that fits it. Nothing here overrides
project-owned architecture (design-system laws, native stacks, docs engines).

## `scaffold` (transitional)

For pre-implementation repositories (today: Axis, Atlas).

- File-existence CI plus an explicit "not yet decided" ADR for each open
  product decision (stack, framework, package identity).
- No publication conventions apply. `private: true` stays until a release
  checklist explicitly removes it.
- Graduates to a full profile on first implementation; graduation is a reviewed
  PR, not a silent drift.

## `public-library`

For repositories shipping publishable npm packages.

- Changesets (or equivalent) per-package versioning; changelog on release.
- `exports`/`files` audit: built output matches the packed files
  (`npm pack --dry-run`, inspected, never published from CI without approval).
- Type declarations where applicable; peer/runtime compatibility declared.
- Provenance via Trusted Publishing (OIDC) preferred; no repo-wide npm
  credentials; publish only from a human-approved, environment-gated step.

## `single-package`

For standalone tools, CLIs or single-purpose libraries that warrant their own
repository (distinct brand, license or maintainer team) without multi-package
monorepo scaffolding.

- Keep a flat single-package layout (`src/`, `tests/`, `package.json` or
  `Cargo.toml`); do not add empty `apps/` or `packages/` directories.
- Pair with `public-library` when publishing to a package registry.

## `monorepo`

For flagship multi-package projects (e.g. Kern, Axis, Atlas).

- Workspace fan-out with one command (`bun run --filter` or equivalent).
- Boundary rules documented and gated (e.g. renderer A never imports renderer
  B; generated files never hand-edited) with a freshness check in CI.
- Changesets (or ecosystem equivalent) configured with the correct `baseBranch`.

## `ecosystem-bucket`

For grouping multiple small reusable libraries that share a single language and
toolchain (e.g. a TypeScript/Bun workspace or a Rust Cargo workspace), created
only when real packages exist (ADR-003).

- Single toolchain, single lockfile, single CI pipeline and grouped Dependabot
  schedule across all member packages.
- Published package names (`@xoroh/*`, `xoroh-*`) stay repository-independent
  so any member can graduate to a standalone repository without breaking
  consumers.
- Member packages share one license (default MIT); a package needing a
  different license or separate write-access team gets a standalone repository
  instead.

## `docs-site` / `app`

- Preview builds, internal link checks, and accessibility checks in CI.
- Deployments gated on a protected environment with required reviewers.

## `foundation` (this repository)

- Template, workflow, skill, and schema changes follow `docs/governance.md`.
- Every change ships with adoption notes in `docs/standards/CHANGELOG.md`.
