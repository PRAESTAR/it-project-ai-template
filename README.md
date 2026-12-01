# IT Project AI Template

**Target audience:** Software Architects, Tech Leads, and Developers  
**Prerequisites:** Git, a GitHub account, and an AI coding assistant (such as Claude Code or Cursor).

This template repository provides a standardized governance and documentation structure for new software projects. It enforces consistent architecture rules, controlled technical language, secret protection, and pre-release security checks from the first commit.

---

## Repository Structure

- **`CLAUDE.md`:** The global project constitution that defines the tech stack, security invariants, and coding conventions.
- **`AGENTS.md`:** The cross-tool entrypoint that connects Cursor, Codex, GitHub Copilot, and other AI assistants to `CLAUDE.md` and `.claude/skills/`.
- **`docs/glossary.md`:** The controlled terminology dictionary compliant with **STN ISO 704** and **ASD-STE100** (bilingual `EN + SK` by default, configurable during setup).
- **`.gitattributes` & `.gitignore`:** Cross-platform Git line-ending rules (`LF` default) and baseline exclusions for local AI session files and secrets.
- **`.claude/settings.json`:** Baseline permission guardrails that block AI access to live `.env` files, private keys, and destructive Git commands.
- **`.claude/skills/init-project/SKILL.md`:** An interactive one-time setup workflow (`/init-project`) that configures the template for a new project.
- **`.claude/skills/release-audit/SKILL.md`:** A pre-release audit workflow (`/release-audit`) that checks dependency versions, configuration parity, and security rules.
- **`.claude/skills/tech-docs-standard/SKILL.md`:** A documentation workflow (`/tech-docs-standard`) compliant with **STN EN IEC/IEEE 82079-1**, **ASD-STE100**, **STN ISO 704**, and **STN 01 6910**.

---

## Initialize a New Project

1. Click **Use this template** on GitHub to create a new repository.
2. Clone the new repository to your local machine.
3. Open your AI coding assistant in the root directory of the repository.
4. Run the `/init-project` skill command.
5. Answer the five setup questions about your tech stack, security rules, language mode, and domain terms.
6. Confirm the removal of the `.claude/skills/init-project/` directory when the assistant asks.
7. **Verification:** Open `CLAUDE.md`, `docs/glossary.md`, and `.claude/skills/release-audit/SKILL.md` to confirm that no `[PLACEHOLDER]` tags remain, then commit all files.

---

## Daily Workflows

- **Write or update documentation:** Run `/tech-docs-standard` before you publish user manuals, guides, or CLI help texts.
- **Prepare a release:** Run `/release-audit` before you tag a new `alpha`, `rc`, or production release.
