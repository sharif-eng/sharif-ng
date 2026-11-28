# CCSE-102 Azure Operations and Administration

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Microsoft Azure" />
  <img src="https://img.shields.io/badge/Cloud%20Operations-232F3E?style=for-the-badge" alt="Cloud Operations" />
  <img src="https://img.shields.io/badge/Cloud%20Security-5C2D91?style=for-the-badge" alt="Cloud Security" />
  <img src="https://img.shields.io/badge/Assessment-In%20Progress-F39C12?style=for-the-badge" alt="Assessment in progress" />
</p>

## Overview

This project documents the practical **CCSE-102 Azure Operations and Administration** assessment. It is organised around four assessment labs and the supporting operational evidence, risk analysis, integrity checks, and final technical report.

The assessment environment uses the supplied **offline Azure simulator** and a local Linux health service. It is not a deployment to a live Microsoft Azure subscription. All documentation will distinguish simulator behaviour from actual Azure platform behaviour.

The repository is being prepared in parallel with local lab execution. Implementation results, command output, screenshots, generated reports, and conclusions will be added only after they have been produced and reviewed.

## Assessment objectives

- Complete and verify each of the four supplied practical labs.
- Understand the administrative and security purpose of each configuration.
- Preserve reproducible commands and relevant simulator output.
- Test the local Linux health service where required by the assessment.
- Record evidence with traceable filenames and timestamps.
- Identify operational/security risks and document appropriate controls.
- Generate and integrity-check the required machine-readable assessment report.
- Produce a concise, technically grounded final report.

## Lab coverage

| Lab | Assessment area | Main focus |
|---|---|---|
| E01 | Governance and RBAC | Access scope, least privilege, governance controls and auditability |
| E02 | Compute and Network | Compute lifecycle, network filtering, exposure review and Linux service checks |
| E03 | Storage and Recovery | Storage controls, data handling, backup/recovery and integrity considerations |
| E04 | Monitoring and Assurance | Monitoring thresholds, audit investigation, risk review and operational assurance |

> The exact task sequence and acceptance criteria are defined by the supplied assessment guides. This table is an orientation map, not a substitute for those instructions.

## Repository structure

```text
E1-CCSE-102-Azure-Operations-Administration/
├── README.md
├── .gitignore
├── lab/
│   └── README.md
├── documentation/
│   ├── assessment-map.md
│   └── evidence-plan.md
├── assets/
│   └── README.md
├── evidence/
│   └── README.md
├── reports/
│   └── README.md
└── templates/
    ├── evidence-log.csv
    └── risk-register.csv
```

The original assessment package will be retained locally in its supplied form. Only the files needed for a reproducible, shareable portfolio record will be copied into this project. Do not commit private credentials, tokens, local simulator state, or unredacted sensitive information.

## Working method

1. **Prepare:** inspect the supplied package and record its version and file layout.
2. **Execute:** work through the official guide for each lab in the local assessment environment.
3. **Verify:** capture the actual command, result, and any relevant service response.
4. **Record:** update the evidence log and risk register from observed results.
5. **Review:** check report output, file integrity, and consistency between evidence and conclusions.
6. **Publish:** add reviewed, redacted evidence and the final report to this repository.

## Evidence and reporting

- Screenshots belong in `assets/`, using numbered names such as `E01-01-...` through `E04-...`.
- Command transcripts and machine-generated evidence belong in `evidence/`.
- The final technical report and its supporting export belong in `reports/`.
- Working templates are in `templates/`.
- Each evidence item should be referenced from the relevant lab section and evidence log.

Screenshots and findings must represent actual execution. Planned evidence is labelled as planned; a test is not marked successful until its result has been checked.

## Environment

| Component | Role |
|---|---|
| Supplied Python simulator (`azlocal.py`) | Offline Azure-like administration and control exercises |
| Supplied lab guides | Assessment instructions and acceptance criteria |
| Local Linux environment | Execution of the health-service practical component |
| `health_service.py` | Local service used by the assessment |
| Git and GitHub | Version control and portfolio publication |

Exact Python, operating-system, simulator, and service versions will be recorded after local inspection.

## Security and publication rules

- Never commit passwords, API keys, access tokens, private keys, or personal account data.
- Do not publish raw local state, caches, virtual environments, or temporary files.
- Review screenshots for credentials, identifiers, browser sessions, and unrelated personal information.
- Preserve original assessment files; do not silently modify supplied scripts or guides.
- Keep conclusions proportional to the evidence and clearly state simulator limitations.

## Project status

| Workstream | Status |
|---|---|
| GitHub project structure | Prepared |
| Assessment package inspection | Pending local verification |
| E01 Governance and RBAC | Pending execution |
| E02 Compute and Network | Pending execution |
| E03 Storage and Recovery | Pending execution |
| E04 Monitoring and Assurance | Pending execution |
| Evidence and risk register | Templates prepared |
| Final report | Pending verified results |

## Author

**Angole Sharif Abubakar**  
BSc Computer Science | Cybersecurity | Cloud Security | Networking
