# CCSE-102 Individual Laboratory Evidence Log

**Student:** Angole Sharif Abubakar  
**Assessment:** CCSE-102 Azure Operations and Administration  
**Practical evidence dates:** 28–29 November 2026

> This public portfolio copy omits the student registration number. The full assessment copy is retained separately for submission.

## Lab 1 — Governance and access

- **Commands/actions:** Simulator initialisation; resource-group creation; analyst write-access check; denied VM creation attempt; resource-group lock/unlock; policy check.
- **Observed output:** Resource group `rg-icdfa-lab` created with `environment=training` and `owner=Student` tags. Analyst write check returned `permitted: false`; VM creation as analyst returned an RBAC DENIED error. Lock and unlock operations completed. Policy check reported one control checked and zero findings.
- **RBAC result:** Analyst write access denied as expected in the simulator.
- **Evidence:** `GR1-L1.png`, `GR2-L1.png`.

## Lab 2 — Compute, network, and Linux service

- **VM:** `vm-demo` created and started; inventory showed Ubuntu (simulated record), B1s, running. Evidence: `NL1-L2.png`.
- **NSG:** `nsg-demo` used default deny; TCP/22 allowed from `192.168.56.0/24`. `192.168.56.20` was allowed and `203.0.113.20` denied. A temporary `0.0.0.0/0` SSH rule triggered a policy finding and was removed. Evidence: `NL2-L2.png` to `NL7-L2.png`.
- **Local service:** `curl http://127.0.0.1:8088/health` returned status `healthy`; listener bound to `127.0.0.1:8088`. Evidence: `NL4-L2.png`.
- **Connection scope:** Localhost-only service check used; no claim of a remote SSH session.
- **Security observation:** The broad SSH rule was a controlled lab test, not a production exposure.

## Lab 3 — Storage, integrity, and recovery

- **Blob:** `operations-file`; SHA-256 `c067bc4c4808c9543f5c295cd5b41364b2705f7e2c6039394230589a1cf934f3`.
- **Storage posture:** Public access disabled; HTTPS-only enabled.
- **Backup:** `known-good`.
- **Restore sequence:** VM `vm-demo` stopped after backup creation; simulator restore performed.
- **Limitation:** The simulator backup represents local simulated inventory/state. It is not a full Azure backup, VM disk snapshot, or independent backup of all blob data.
- **Evidence:** `SBR1-L3.png` to `SBR6-L3.png`.

## Lab 4 — Monitoring and assurance

- **Rule:** `high-cpu`, metric `cpu_percent`, threshold 85.
- **Later sample set:** 32%, 86%, 94%, and 8%; two alerts were shown for `vm-demo` at 86% and 94%.
- **Audit review:** Captured events include RBAC denial, group lock/unlock, VM lifecycle, NSG changes/tests, blob upload, backup creation, VM stop/restore, and monitoring rule/sample operations.
- **Evidence:** `MA1-L4.png` to `MA9-L4.png`.
- **Chronology:** The generated JSON at 11:34:50 UTC predates the monitoring rule/sample recreation at 12:07:22–12:07:30 UTC. The later screenshots are the evidence for the final monitoring state.

## Academic integrity and AI assistance

I performed the practical activities using local resources and did not use real Microsoft Azure resources. AI assistance was used to organise and explain the submitted evidence and prepare the report structure; the practical results and screenshots are based on my supplied lab evidence.
