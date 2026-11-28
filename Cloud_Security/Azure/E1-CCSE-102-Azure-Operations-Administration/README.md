# CCSE-102 Azure Operations and Administration

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Microsoft Azure" />
  <img src="https://img.shields.io/badge/Cloud%20Operations-232F3E?style=for-the-badge" alt="Cloud Operations" />
  <img src="https://img.shields.io/badge/Cloud%20Security-5C2D91?style=for-the-badge" alt="Cloud Security" />
  <img src="https://img.shields.io/badge/Lab%20Execution-Completed-2EA44F?style=for-the-badge" alt="Lab execution completed" />
</p>

## Overview

This project records my practical work for the **CCSE-102 Azure Operations and Administration** assessment. I completed the four practical labs covering governance and access management, compute and networking, storage and recovery, and monitoring and assurance.

The assessment environment used the supplied **offline Azure simulator** together with a local Linux health service. It was not a deployment to a live Microsoft Azure subscription. I have kept that distinction explicit throughout the project so that simulated behaviour is not presented as activity in a production Azure tenant.

The practical exercises have been completed locally and I captured screenshots during the work. The repository documentation is being organised around those activities; individual findings and evidence references will be finalised against the original screenshots and generated outputs before the report is treated as submission-ready.

## Assessment objectives

The work focused on applying and evaluating the following operational and security concepts:

- Governance controls, resource organisation, and role-based access control.
- Compute administration and network access restrictions.
- Storage security, backup, recovery, and data integrity.
- Monitoring, alert conditions, audit investigation, and operational assurance.
- Evidence handling, risk analysis, and clear technical reporting.

## Lab coverage

| Lab | Assessment area | Work completed |
|---|---|---|
| E01 | Governance and RBAC | Completed the governance and access-control practical activities. |
| E02 | Compute and Network | Completed the compute, network-control, and local service activities. |
| E03 | Storage and Recovery | Completed the storage, backup, recovery, and integrity activities. |
| E04 | Monitoring and Assurance | Completed the monitoring, audit, and assurance activities. |

The detailed record for each lab is maintained in [Practical Lab Reports](documentation/assessment-map.md). Specific configuration values and test outcomes are recorded only where supported by the corresponding evidence.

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

The original assessment package was retained in my local working environment. This repository contains the project documentation and the material selected for portfolio publication. Supplied assessment files are not represented as my original work.

## Environment

| Component | Role in the assessment |
|---|---|
| Supplied Python simulator (`azlocal.py`) | Provided the offline Azure-like administration exercises. |
| Supplied lab guides | Defined the practical tasks and assessment requirements. |
| Local Linux environment | Supported the local health-service practical component. |
| `health_service.py` | Provided the service used for the local health checks. |
| Git and GitHub | Supported version control and publication of the project record. |

The simulator represented selected Azure-style operations in a local environment. Consequently, results from the practical exercises demonstrate my work with the supplied simulator and local service, not a live Azure deployment.

## Implementation and reporting

I completed all four practical labs and captured screenshots during execution. I organised the project documentation by assessment area and established separate locations for screenshots, execution evidence, and the final report.

The supporting assessment map describes the purpose of each lab, the work carried out, the verification performed, and the lessons drawn from the exercises. The evidence index records how screenshots and generated outputs relate to the practical work. Detailed configuration values, command output, timestamps, and test results are being matched to the original evidence before final publication.

## Evidence and technical records

- `assets/` contains the screenshots selected for publication.
- `evidence/` contains relevant command transcripts, simulator exports, and verification output.
- `documentation/assessment-map.md` records the four lab activities and their technical significance.
- `documentation/evidence-plan.md` describes the evidence naming and traceability conventions used in this project.
- `reports/` is reserved for the consolidated assessment report.
- `templates/` contains the evidence log and risk-register formats used to organise the assessment record.

Only genuine evidence from my own execution is included. Any result that cannot be matched to a screenshot, command output, audit record, or generated file remains unclaimed.

## Security and publication considerations

I kept the original assessment material separate from the portfolio copy and excluded local state, caches, virtual environments, and temporary files from version control. Before publication, evidence is reviewed for credentials, tokens, private identifiers, and unrelated personal information. The report also identifies the limitations of the offline simulator.

## Project status

| Workstream | Status |
|---|---|
| GitHub project structure | Prepared |
| E01 Governance and RBAC | Practical lab completed locally |
| E02 Compute and Network | Practical lab completed locally |
| E03 Storage and Recovery | Practical lab completed locally |
| E04 Monitoring and Assurance | Practical lab completed locally |
| Screenshots | Captured locally; publication and evidence mapping in progress |
| Execution records and risk analysis | Under evidence review |
| Consolidated technical report | Pending final evidence review |

## Author

**Angole Sharif Abubakar**  
BSc Computer Science | Cybersecurity | Cloud Security | Networking
