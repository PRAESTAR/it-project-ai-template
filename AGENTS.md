# AI Agent Instructions

Read and enforce [`CLAUDE.md`](./CLAUDE.md) as the single source of truth for project architecture, security invariants, coding conventions, and essential commands.

## Mandatory References & Workflows

- **Project Constitution:** [`CLAUDE.md`](./CLAUDE.md)
- **Approved Terminology:** [`docs/glossary.md`](./docs/glossary.md) — use exact approved terms and never use listed deprecated synonyms.
- **First-Time Template Setup:** [`.claude/skills/init-project/SKILL.md`](./.claude/skills/init-project/SKILL.md) — run only when the user explicitly requests `/init-project`.
- **Technical Documentation Standard:** [`.claude/skills/tech-docs-standard/SKILL.md`](./.claude/skills/tech-docs-standard/SKILL.md) — apply whenever writing or updating `README.md`, user manuals, or CLI help texts.
- **Pre-Release Audit:** [`.claude/skills/release-audit/SKILL.md`](./.claude/skills/release-audit/SKILL.md) — execute before tagging a release.
