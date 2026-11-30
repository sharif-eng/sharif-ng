# Evidence Record and Traceability

I captured screenshots while completing the four CCSE-102 practical labs. This document records the naming convention and evidence-handling approach used to organise those materials for review and portfolio publication.

## Evidence naming convention

I use the lab identifier, a two-digit sequence, and a short description so that each item can be traced to a practical activity. Examples of the naming pattern include:

- `E01-01-governance-initial-state.png`
- `E01-02-role-scope.png`
- `E02-01-compute-state.png`
- `E03-01-storage-configuration.png`
- `E04-01-monitoring-result.png`

These are naming examples only. The final evidence index uses the actual filenames of the screenshots and outputs selected for publication.

## Evidence quality and handling

I organised the evidence around the activity it supports. The review considers whether the tool or environment is identifiable, whether the relevant configuration or command and its result are readable, and whether the item supports the finding made in the report. Screenshots and transcripts are also checked for credentials, tokens, private identifiers, and unrelated personal information.

Where an original generated file is relevant to integrity verification, its original form is retained locally. If a redacted version is published, it is identified as a redacted copy. Hashes are reported only where the assessment or workflow required them, with the exact file identified.

## Evidence categories

| Category | Project location | Purpose |
|---|---|---|
| Screenshots | `assets/` | Visual record of configuration, tests, and observed results. |
| Command transcripts | `evidence/` | Record of relevant commands and their actual output. |
| Machine-readable output | `evidence/` | Simulator exports and verification output used to support findings. |
| Risk assessment | `templates/risk-register.csv` | Structured record of identified risks and their treatment. |
| Final narrative | `reports/` | Consolidated technical account of the assessment. |

## Traceability

Each published evidence item is associated with the relevant lab and a short factual description in the evidence log. Findings in the practical lab report are linked to the material that supports them. The distinction between simulator output and local Linux service output is preserved throughout the record.

The practical screenshots were captured locally. Their final filenames, publication status, and detailed references are being reconciled with the original files before the consolidated report is finalised.
