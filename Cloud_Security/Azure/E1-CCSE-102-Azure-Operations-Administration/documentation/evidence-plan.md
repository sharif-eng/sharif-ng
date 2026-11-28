# Evidence Plan

Use this plan to keep evidence consistent, reviewable, and traceable. Capture evidence during execution rather than recreating it later.

## Naming convention

Use the lab number, a two-digit sequence, and a short descriptive label:

- `E01-01-governance-initial-state.png`
- `E01-02-role-scope.png`
- `E02-01-compute-state.png`
- `E03-01-storage-configuration.png`
- `E04-01-monitoring-result.png`

Choose the filename that matches what the screenshot actually shows. These examples are naming guidance, not claims that the evidence already exists.

## Evidence quality checklist

For every screenshot or transcript:
1. Show enough context to identify the relevant tool or test.
2. Include the command or configuration and the resulting output where practical.
3. Keep text readable and avoid unnecessary cropping.
4. Capture failures as well as successful verification when they explain troubleshooting.
5. Remove secrets, tokens, passwords, private identifiers, and unrelated personal information.
6. Add the evidence item to `../templates/evidence-log.csv` with a short factual description.

## Evidence categories

| Category | Preferred location | Examples |
|---|---|---|
| Visual proof | `assets/` | Configuration state, command output, service response |
| Command transcript | `evidence/` | Relevant commands and their actual output |
| Machine-readable output | `evidence/` | Simulator JSON or integrity-check output |
| Risk assessment | `templates/risk-register.csv` | Identified risk, likelihood, impact, mitigation |
| Final narrative | `reports/` | Technical report and supporting summary |

## Integrity and authenticity

Keep original generated files unchanged when their integrity is part of the assessment. If a redacted copy is needed for publication, retain the original locally and clearly identify the published copy as redacted. Record hashes only when the assessment or workflow requires them, and state which exact file was hashed.
