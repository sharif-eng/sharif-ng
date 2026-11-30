# CCSE-102 Azure Operations and Administration

<p align="center">
  <img src="https://img.shields.io/badge/Cloud%20Operations-Assessment-0078D4?style=for-the-badge" alt="Cloud operations assessment" />
  <img src="https://img.shields.io/badge/Labs-4%2F4%20Completed-2EA44F?style=for-the-badge" alt="Four labs completed" />
  <img src="https://img.shields.io/badge/Environment-Offline%20Simulation-6B7280?style=for-the-badge" alt="Offline simulation" />
</p>

## Overview

I completed the four practical labs for the **CCSE-102 Azure Operations and Administration** assessment using the supplied offline Azure-style simulator and a local Linux health service. The work covers governance and RBAC, compute and network security, storage and recovery, and monitoring and assurance.

**Environment boundary:** the simulator does not create or manage resources in Microsoft Azure. Simulator outputs are identified as local simulation evidence; the health endpoint is a local Linux service. This project does not claim a live Azure deployment.

## Assessment work completed

| Lab | Area | Practical work and key result |
|---|---|---|
| E01 | Governance and RBAC | Created and tagged the resource group; checked role permissions; confirmed analyst write/VM-create denial; exercised resource-group lock and unlock. |
| E02 | Compute and Network | Created and started the simulated Ubuntu VM; tested NSG allow/deny decisions; introduced and removed a broad SSH rule after policy detection; checked the localhost health service. |
| E03 | Storage and Recovery | Configured simulated storage protections; uploaded and integrity-checked a blob; created a known-good state backup; stopped the VM and restored the simulator state. |
| E04 | Monitoring and Assurance | Configured an 85% CPU threshold; evaluated four synthetic samples; observed alerts at 86% and 94%; reviewed audit events and documented five risks. |

## Technical findings

- The analyst write check returned `permitted: false`, and the attempted VM creation was denied.
- The network simulator allowed TCP/22 from `192.168.56.20` within the configured `192.168.56.0/24` source range and denied `203.0.113.20`.
- A temporary SSH allow rule from `0.0.0.0/0` was detected by policy and removed. This was a controlled lab test, not evidence of a production host exposed to the internet.
- The local service responded healthy at `127.0.0.1:8088`; it was bound to loopback.
- The simulated storage account was configured with public access disabled and HTTPS-only enabled. The uploaded `operations-file` SHA-256 recorded in the lab was `c067bc4c4808c9543f5c295cd5b41364b2705f7e2c6039394230589a1cf934f3`.
- The later monitoring evidence shows four samples (32%, 86%, 94%, 8%) and two alerts above the 85% threshold.

## Important evidence chronology

The generated `cloud_operations_report.json` is timestamped **2026-11-29 11:34:50 UTC** and records `alerts_defined: {}`. The monitoring rule and samples were recreated later, at approximately **12:07:22–12:07:30 UTC**, and are evidenced by `MA8-L4.png` and `MA9-L4.png`. The original JSON is retained unchanged; the later screenshots are treated as subsequent evidence, not as content already present in that JSON.

## Repository map

- [Lab guides and environment notes](lab/README.md)
- [Assessment map and lab explanations](documentation/assessment-map.md)
- [Evidence traceability and handling](documentation/evidence-plan.md)
- [Evidence index](evidence/evidence-index.md)
- [Individual evidence log](evidence/individual-evidence-log.md)
- [Risk register](templates/risk-register.csv)
- [Consolidated technical report](reports/CCSE-102_Assessment_Report.md)
- `assets/screenshots/` — location for the original 24 lab screenshots.
- `reports/` — location for the final PDF report and supporting report files.
- `evidence/` — location for the original JSON report and supporting records selected for publication.

## Risk assessment

Five risks were recorded: privileged subscription-level Owner access (15), SSH allowed from the full lab subnet (8), an unlocked resource group (9), recovery from an older state snapshot (12), and loss of monitoring configuration during restore (9). Scores are indicative likelihood × impact estimates, not measured probabilities. The two recovery risks are related and should be considered together to avoid double-counting.

## Publication and privacy

This public portfolio repository contains the technical project record. I have not included my student registration number in the public documentation. Before adding screenshots or the PDF, review them for personal identifiers, credentials, tokens, and unrelated information. The full assessment copy containing student details should be retained for submission rather than published publicly.

## Author

**Angole Sharif Abubakar**  
BSc Computer Science | Cybersecurity | Cloud Security | Networking
