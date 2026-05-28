# ECC Integration for OpenFertility

OpenFertility adopts the **Everything Claude Code (ECC)** baseline to standardize planning, implementation, testing, and security practices for fertility ML workflows.

## What is integrated

- `.github/copilot-instructions.md` — ECC baseline Copilot Chat workflow and security guidance.
- `.claude/rules/common/` — common standards for coding style, git workflow, testing, and security.
- `.claude/rules/python/` — Python-focused rules for coding style, testing, and security in ML/data pipelines.

## Copilot Chat commands

Use the ECC prompt workflow from Copilot Chat:

- `/plan` — break down complex work into safe implementation phases.
- `/tdd` — follow red/green/refactor with tests-first development.
- `/security-review` — run explicit security review before commit/release.
- `/code-review` — review correctness, maintainability, and regressions.

## Security requirements for fertility data

Because this project can process sensitive fertility and patient-adjacent data:

- Treat all dataset fields as sensitive by default.
- Validate and sanitize all external input (datasets, CSVs, API payloads, file paths).
- Never commit secrets, credentials, or private dataset snapshots.
- Avoid exposing PII/PHI in logs, errors, notebooks, or exported artifacts.
- Use least-privilege access for data storage and model-serving integrations.
- Complete the ECC security checklist before every commit.

## Testing requirements for ML models

OpenFertility follows ECC testing baseline:

- Target **80%+ coverage** for maintained modules.
- Keep all three layers where applicable:
  - Unit tests for preprocessing, transforms, utilities, and model helpers.
  - Integration tests for dataset loading/splitting and training/evaluation pipelines.
  - E2E tests for critical prediction/reporting workflows.
- For model changes, include regression checks (metrics, deterministic seeds, or baseline comparisons) to prevent silent quality drift.
