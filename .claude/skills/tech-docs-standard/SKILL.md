---
name: tech-docs-standard
description: Writes and audits technical documentation, user manuals, CLI help texts, and localized guides in strict compliance with STN EN IEC/IEEE 82079-1, ASD-STE100, STN ISO 704, and STN 01 6910.
argument-hint: "[file-path-or-topic]"
---

# Technical Documentation & Terminology Skill

Use this skill whenever creating, updating, or auditing `README.md`, installation manuals, CLI `--help` texts, glossaries, API guides, or operational documentation for the project.

---

## Part 1: Structure & Safety (STN EN IEC/IEEE 82079-1)
1. **Target Audience & Prerequisites First:**
   - Clearly state who the document is for (for example: *System Administrator*, *Backend Developer*, *Security Auditor*).
   - List all required tools, versions, permissions, and network ports **before** the first procedural step.
2. **Standardized Safety & Risk Callouts (ISO 3864 / ANSI Z535 style):**
   - Place safety or data-loss warnings **immediately before** the step where the risk occurs, never after.
   - Use strict signal words based on consequence severity:
     - **`DANGER` / `WARNING`:** Irreversible data loss, security compromise, or complete service outage (for example: losing a master encryption key or mounting an incompatible database engine version onto a production volume).
     - **`CAUTION`:** Minor service degradation, temporary cache miss, or recoverable misconfiguration.
     - **`NOTICE`:** Important operational information not related to risk (for example: DNS or TLS certificate propagation delay).
   - Every warning must contain three parts: **Signal word + Hazard description + How to avoid it**.
3. **Task-Oriented Sequential Structure:**
   - Separate **Conceptual information** (how it works), **Reference information** (CLI flags, environment variables), and **Procedural tasks** (step-by-step instructions).
   - Every procedure must end with a **Verification step** (how the user confirms the task succeeded, for example: running a CLI health command or verifying an HTTP `200` response).
4. **Lifecycle Coverage:**
   - Ensure operational documentation covers the full product lifecycle: **Installation -> Configuration -> Normal Operation -> Backup & Maintenance -> Upgrade -> Troubleshooting -> Decommissioning / Data Erasure**.

---

## Part 2: Controlled English Language (ASD-STE100)
Apply these rules to every English sentence inside the document:
1. **One Word = One Meaning:**
   - Use approved English words strictly in their primary meaning.
   - Do not use synonyms for the same concept. Enforce the exact approved terms defined in `docs/glossary.md` and reject listed deprecated synonyms.
2. **Sentence Length & One Action per Step:**
   - **Procedural steps:** Maximum **20 words** per sentence. One action per numbered step.
   - **Descriptive text:** Maximum **25 words** per sentence.
3. **Active Voice & Imperative Mood:**
   - Use active voice only (for example: *"The reverse proxy issues the TLS certificate"*, NOT *"The TLS certificate is issued by the reverse proxy"*).
   - Start every numbered step with an imperative verb (`Run`, `Set`, `Copy`, `Verify`, `Add`).
4. **Strict Verb Tenses & Modals:**
   - Use only: Infinitive, Imperative, Simple Present, Simple Past, and Future with `will`.
   - **Forbidden:** Do not use `-ing` forms (gerunds/participles) as verbs or sentence starters.
   - Use `must` for mandatory actions and `can` for optional actions. Do not use `should`, `may`, or `might`.
5. **Short Noun Clusters & Articles:**
   - Maximum **3 nouns** in a row.
   - Always include articles (`a`, `an`, `the`) before nouns in prose.
   - Replace Latin abbreviations (`e.g.`, `i.e.`, `etc.`) with `for example`, `that is`, or explicit items.

---

## Part 3: Terminology Design (STN ISO 704)
When defining new concepts in `docs/glossary.md`, architecture docs, or API/MCP tool descriptions:
1. **Intensional Definitions:** Define every term by stating its broader category plus its distinguishing characteristics (for example: *"An API key is a secret credential that authenticates administrative requests to the control plane."*).
2. **No Circular Definitions:** Never use the defined term or its root word inside its own definition.
3. **One Concept = One Term:** Maintain a strict 1:1 mapping between a technical concept and its approved term across English and any configured secondary language in `docs/glossary.md`.

---

## Part 4: Slovak Typography & Formal Formatting (STN 01 6910)
Apply these rules **when writing or translating content into Slovak** (default `EN + SK` mode, such as Slovak UI/CLI strings, localized manuals, `docs/glossary.md` equivalents, or legal/business documents; skip when `CLAUDE.md` sets `EN only`):
1. **Numbers & Units:** Separate numbers from units and symbols with a non-breaking space (write `90 %`, `16 jadier`, `8 GB`, NOT `90%`). Use a decimal comma (`0,55`, not `0.55`).
2. **Dates & Time:** Write dates in the format `1. 12. 2026` (with spaces after dots) or `1. decembra 2026`.
3. **Quotation Marks & Dashes:** Use Slovak quotation marks (`„text“`) instead of English (`"text"`). Distinguish between a hyphen without spaces (`e-mail`, `app-cli`) and an en-dash with spaces (` – `) for ranges or pauses.
4. **Punctuation Spacing:** Never put a space before punctuation marks (`.`, `,`, `:`, `;`, `?`, `!`), and always put one space after them.

---

## Execution Workflow
1. **Audit Structure (IEC/IEEE 82079-1):** Check that target audience, prerequisites, risk warnings (before risky steps), and verification steps are present.
2. **Rewrite Text (ASD-STE100 & ISO 704):** Convert passive voice to active, split sentences over 20/25 words, remove `-ing` verb forms, and enforce intensional definitions and `docs/glossary.md`.
3. **Apply Local Rules (STN 01 6910):** If the target text is in Slovak, format numbers, units, dates, and quotation marks accordingly.
4. **Output:** Deliver the compliant Markdown document followed by a brief compliance summary.
