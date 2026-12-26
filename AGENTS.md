# AGENTS.md — Xoroh OSS governance hub

Start at the [xoroh/xoroh governance map](docs/README.md). Check [projects.json](projects.json) with `bun run check:index` when routing work.

This repository is the canonical home for Xoroh open-source standards,
templates, and coordination. Skill: `.agents/skills/xoroh-repository/SKILL.md` (mandatory — read it before any task).

1. Work in this repository only; other repos are read-only context unless a task explicitly authorizes changes. Never access the private product monorepo.
2. Never publish, release, tag, deploy, merge, push to `main`, change remote settings, or run destructive Git operations without explicit authorization.
3. No secrets in files, logs, or prompts. Never bypass failing checks.
4. Read the relevant skill and procedure before any consequential action; human approval is required before irreversible steps.
5. Preserve unrelated work; verify against `docs/standards/`; report commands, results, failures, and approval requirements.

## Follow-up during scoped work

Update affected local docs and checks with behavior changes. For unrelated actionable findings,
return a concise sanitized note to the operator for central triage with repository, path, impact
and a verification step. Stay in this checkout. Never publish a report automatically. Follow
the project's private reporting process for security issues.

[Skill index](.agents/skills/README.md) · [Governance guide](docs/governance-guide.md)

Follow the [documentation rule](docs/governance-guide.md#write-decisions-and-generate-reference-material). Explain decisions and operations. Generate code and API references from their source.
