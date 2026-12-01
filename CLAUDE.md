# [PLACEHOLDER: PROJECT_NAME] — Project Constitution

[PLACEHOLDER: PROJECT_ONE_LINE_SUMMARY]

## 1. Architecture & Components
- **[PLACEHOLDER: PRIMARY_SERVICE_OR_MODULE]:** [PLACEHOLDER: RESPONSIBILITY_AND_BOUNDARIES]
- **[PLACEHOLDER: SECONDARY_SERVICE_OR_CLIENT]:** [PLACEHOLDER: RESPONSIBILITY_AND_BOUNDARIES]
- **Data Stores & Infrastructure:**
  - **[PLACEHOLDER: PRIMARY_DATASTORE]:** [PLACEHOLDER: DATASTORE_ROLE_AND_RULES]

## 2. Core Engineering & Security Rules
- **Authentication & Isolation:** [PLACEHOLDER: AUTH_TENANCY_OR_ACCESS_CONTROL_INVARIANT]
- **Transactional & Data Integrity:** [PLACEHOLDER: TRANSACTION_IDEMPOTENCY_OR_STATE_INVARIANT]
- **Privacy & Secret Handling:** Never commit credentials or read live `.env` files. [PLACEHOLDER: PRIVACY_CONSENT_OR_NETWORK_SECURITY_INVARIANT]
- **Interface Contracts:** [PLACEHOLDER: API_CLI_OR_SDK_CONTRACT_INVARIANT]

## 3. Coding Conventions ([PLACEHOLDER: PRIMARY_LANGUAGE_AND_RUNTIME])
- [PLACEHOLDER: LANGUAGE_COMPILER_AND_TYPING_RULES]
- [PLACEHOLDER: ARCHITECTURE_PATTERN_AND_DEPENDENCY_RULES]
- Reflect all configuration and environment variable changes simultaneously across `[PLACEHOLDER: CONFIG_PARITY_FILES]` (for example: `.env.example`, `docker-compose.yml`, and deployment manifests).

## 4. Essential Commands
- **Build:** `[PLACEHOLDER: BUILD_COMMAND]`
- **Test:** `[PLACEHOLDER: TEST_COMMAND]`
- **Lint / Format:** `[PLACEHOLDER: LINT_COMMAND]`
- **Local stack:** `[PLACEHOLDER: LOCAL_DEV_COMMAND]`

## 5. Documentation & Terminology
- Follow the approved domain terminology in `@docs/glossary.md` for all code comments, CLI `--help` texts, API/MCP schemas, error messages, and documentation.
- Documentation language mode: **[PLACEHOLDER: DOCS_LANGUAGE_MODE]** (default: `EN + SK`).
- When creating or editing user manuals, `README.md`, or operational guides, invoke the `/tech-docs-standard` skill (`STN EN IEC/IEEE 82079-1`, `ASD-STE100`, `STN ISO 704`, and `STN 01 6910`).
