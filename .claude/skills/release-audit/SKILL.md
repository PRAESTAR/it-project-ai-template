---
name: release-audit
description: Pre-release audit workflow. Checks dependency freshness and CVEs, configuration and version parity across deployment manifests, and project security invariants.
argument-hint: "[target-version]"
---

# [PLACEHOLDER: PROJECT_NAME] Pre-Release & Stack Audit

Execute this workflow whenever preparing a new release tag (for example: `1.0.0-alpha.1`, `1.0.0-rc.1`, `1.0.0`). When `$ARGUMENTS` provides a target version, verify that every manifest and deployment artifact matches that exact version string.

## Step 1: Stack & Dependency Freshness Check
1. Inspect current runtime, library, and infrastructure versions across the repository:
   - **Application & SDK manifests:** [PLACEHOLDER: APP_DEPENDENCY_MANIFESTS]
   - **Container & infrastructure images:** [PLACEHOLDER: INFRA_IMAGE_MANIFESTS]
2. Search for the latest stable (GA) releases and published security advisories (CVEs) for these components.
3. Report findings categorized as:
   - **[CRITICAL / PATCH]:** Security fixes or patch updates to apply immediately before tagging.
   - **[MINOR]:** Safe backward-compatible updates within the current major version.
   - **[MAJOR DECISION]:** New major versions with a summary of breaking changes and cloud/infrastructure compatibility.

## Step 2: Configuration & Version Parity Check
Verify that the target release version and environment variables match across all build and deployment artifacts:
- [PLACEHOLDER: VERSION_AND_CONFIG_PARITY_FILES]
- Flag any environment variable or configuration option read in application code that is missing from `.env.example` or deployment manifests.
- Confirm that no live credentials, API keys, or private endpoints appear in tracked files.

## Step 3: Security & Data Integrity Review
Audit recent changes (`git diff` since the previous release tag, or the full codebase before `1.0.0`) against the non-negotiable invariants in `CLAUDE.md`:
1. **[PLACEHOLDER: SECURITY_INVARIANT_1_NAME]:** [PLACEHOLDER: SECURITY_INVARIANT_1_CHECK]
2. **[PLACEHOLDER: SECURITY_INVARIANT_2_NAME]:** [PLACEHOLDER: SECURITY_INVARIANT_2_CHECK]
3. **[PLACEHOLDER: SECURITY_INVARIANT_3_NAME]:** [PLACEHOLDER: SECURITY_INVARIANT_3_CHECK]
4. **Interface & Terminology Contract:** Verify that new endpoints, CLI flags (`--help`, `--json`), error messages, and documentation strictly follow approved terms in `docs/glossary.md`.

## Output Format
Produce a concise Markdown checklist divided into **Blockers (Must Fix Before Tag)**, **Warnings**, and **Passed Checks**.
