---
name: init-project
description: Interactive one-time setup workflow that configures CLAUDE.md, docs/glossary.md, release-audit, README.md, and .gitignore for a new project.
argument-hint: "[optional-project-brief]"
disable-model-invocation: true
---

# Project Initialization Workflow (`/init-project`)

Execute this one-time interactive setup to transform the template repository into a configured software project. Communicate with the user in the language they use when invoking this command (for example: Slovak or English), while writing repository artifacts according to the chosen documentation language mode.

---

## Phase 1: Workspace Discovery & Five Setup Questions

1. Inspect the repository root for existing source files, package manifests (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `*.sln`, `Directory.Build.props`, `pom.xml`), or deployment files (`Dockerfile`, `docker-compose.yml`, Helm charts).
2. If existing files or `$ARGUMENTS` already reveal parts of the stack, pre-fill suggested answers so the user only needs to confirm or adjust them.
3. Ask the user these **five setup questions** in a single concise message and **wait for their response** before editing any files:
   1. **Project Identity & Audience:** What is the project name, a one-sentence summary of its purpose, and its primary target audience (for example: Developers, DevOps/SysAdmins, End Users)?
   2. **Architecture & Tech Stack:** Which languages/runtimes, frameworks, deployable components (for example: API, worker, web client, CLI, SDKs), and data stores make up the system, and what are the standard build, test, lint, and local-dev commands?
   3. **Configuration & Deployment Artifacts:** Which configuration files and deployment manifests must maintain version and environment variable parity (for example: `.env.example`, `docker-compose.yml`, `Dockerfile`, Helm `values.yaml`, package manifests)?
   4. **Security & Engineering Invariants:** What non-negotiable architectural or security rules must never be violated (for example: tenant isolation on queries, transactional outbox, SSRF protection, GDPR/consent handling, or CLI `--json` output contracts)?
   5. **Terminology & Language Mode:**
      - Confirm the documentation language mode: **`EN + SK`** (default — includes Slovak equivalents in `docs/glossary.md` and applies `STN 01 6910` for Slovak outputs), **`EN only`** (removes the localized column from `docs/glossary.md`), or **`EN + <Other Language>`**.
      - List 5 to 12 core domain and architecture terms (plus any deprecated synonyms to forbid) to populate `docs/glossary.md`.

---

## Phase 2: Configure Governance, Skills, and Project Files

After receiving the user's answers, update the repository files in full:

1. **`CLAUDE.md`:**
   - Replace every `[PLACEHOLDER: ...]` tag with concise, project-specific rules across all five sections (Architecture & Components, Core Engineering & Security Rules, Coding Conventions, Essential Commands, Documentation & Terminology).
2. **`docs/glossary.md`:**
   - Replace `[PLACEHOLDER: PROJECT_NAME]` and organize terms into logical sections (for example: Architecture Components, Core Domain Concepts, Security & Credentials).
   - Write every definition in strict compliance with **STN ISO 704** (intensional definition: *broader category + distinguishing characteristics*, zero circular definitions) and **ASD-STE100** (active voice, <= 25 words, no `-ing` verb forms, no Latin abbreviations).
   - Keep the `Slovak Equivalent (SK)` column (formatted per **STN 01 6910**) when language mode is `EN + SK`. Remove that column if the user chose `EN only`, or adapt it to the user's chosen secondary language.
3. **`.claude/skills/release-audit/SKILL.md`:**
   - Replace every `[PLACEHOLDER: ...]` tag so Step 1 inspects the exact runtime/package/container manifests of this stack, Step 2 checks version and environment parity across the project's real deployment files, and Step 3 audits the project's specific security and data-integrity invariants.
4. **`README.md`:**
   - Replace the template onboarding instructions with a clean project `README.md` compliant with `/tech-docs-standard` (`STN EN IEC/IEEE 82079-1` and `ASD-STE100`):
     - State **Target audience** and **Prerequisites** at the top.
     - Summarize the system architecture using exact terms from `docs/glossary.md`.
     - Provide a numbered **Local Setup** procedure (<= 20 words per step, imperative verbs) ending with an explicit **Verification** step.
     - List essential development commands and reference `CLAUDE.md`, `docs/glossary.md`, `/tech-docs-standard`, and `/release-audit`.
5. **`.gitignore`:**
   - Create (or update) a `.gitignore` tailored to the selected tech stack, build artifacts, IDE/OS files, and secret files (`.env`, `.env.local`, `.env.*.local`, `*.pem`, `*.key`, `*.pfx`, `*.p12`, `secrets/`), while keeping `!.env.example` tracked.

---

## Phase 3: Verification & Cleanup

1. Search `CLAUDE.md`, `docs/glossary.md`, `.claude/skills/release-audit/SKILL.md`, and `README.md` for `[PLACEHOLDER` to verify that **zero placeholder tags remain**.
2. Ask the user for explicit confirmation to delete `.claude/skills/init-project/`.
3. Once the user confirms:
   - Delete the `.claude/skills/init-project/` directory.
   - Edit `AGENTS.md` to remove the `First-Time Template Setup` bullet referencing `.claude/skills/init-project/SKILL.md`.
4. Present a concise summary of all generated and updated files, and instruct the user to review `git diff` and commit the initialized repository.
