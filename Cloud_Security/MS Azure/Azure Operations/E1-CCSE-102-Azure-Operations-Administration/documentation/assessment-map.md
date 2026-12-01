# CCSE-102 Practical Assessment — Lab Explanations

## Environment and scope

I performed the assessment using the supplied local Azure-style simulator and a localhost Linux health service. The simulator models selected administration concepts; it is not Azure CLI, does not authenticate against Microsoft Entra ID, and does not provision actual Azure resources. All simulated resource states, network decisions, policy findings, metrics, and audit events must be interpreted within that boundary.

## E01 — Governance and role-based access control

### Work performed and observed result

I initialised the simulator and created the resource group `rg-icdfa-lab`, using the tags `environment=training` and `owner=Student`. I checked the analyst's write permission and attempted a VM creation as analyst. The permission check returned `permitted: false`, and the VM creation attempt was denied. I also exercised resource-group lock and unlock operations. The captured policy check reported one item checked and zero findings.

The generated simulator inventory lists `student-admin` as Owner and `auditor` as Reader at subscription scope.

### Explanation

- **Owner vs Reader:** Owner is a highly privileged role that can manage resources and access assignments within its scope. Reader can inspect resources but does not grant permission to change them. The separation supports administrative control and independent audit visibility.
- **Scope:** Azure role assignments can be applied at management-group, subscription, resource-group, or individual-resource scope. A higher-level assignment can apply to descendants, so broad scopes increase the impact of excessive permissions.
- **Tags:** Tags are key-value metadata used for resource ownership, environment classification, inventory, cost allocation, and governance. The lab tags identify the resource group as training and record its owner.
- **Locks:** A CanNotDelete lock protects against deletion while allowing normal permitted operations; a ReadOnly lock blocks modifications as well as deletion. The practical exercise demonstrated locking and unlocking. The final inventory showed the group unlocked, so a production environment should apply a lock according to its protection requirements.
- **Simulator limitation:** The exercise models selected RBAC decisions. It does not reproduce Entra ID authentication, token issuance, the full Azure role-definition/condition model, or enforcement against real Azure Resource Manager resources.

### Finding

The denied analyst write operation demonstrates the tested least-privilege restriction in the simulator. Subscription-level Owner assignments remain highly privileged and should be limited and reviewed.

### Evidence

**RBAC and governance evidence**

[![Lab 1 governance and role assignment evidence](../assets/screenshots/GR1-L1.png)](../assets/screenshots/GR1-L1.png)

[![Lab 1 permission validation evidence](../assets/screenshots/GR2-L1.png)](../assets/screenshots/GR2-L1.png)

## E02 — Compute, network security, and Linux service

### Work performed and observed result

I created and started the simulated VM `vm-demo`, recorded as an Ubuntu simulated record with size B1s. I created `nsg-demo` with a default-deny posture and an allow rule for TCP/22 from `192.168.56.0/24`.

The test from `192.168.56.20` to TCP/22 was allowed. The test from `203.0.113.20` was denied. I temporarily introduced a broad TCP/22 rule from `0.0.0.0/0` as a controlled test. The policy check identified SSH allowed from any IPv4 source; I removed the temporary rule and checked the policy again.

The local health service returned a healthy response at `http://127.0.0.1:8088/health`; the listener was bound to loopback.

### Explanation

- **Allow vs deny:** The trusted test source matched the configured subnet allow rule. The external test source did not match it and was denied by the default-deny posture.
- **Why unrestricted SSH is risky:** `0.0.0.0/0` represents all IPv4 source addresses. If routed to an exposed SSH endpoint, this permits connection attempts from any IPv4 source and increases exposure to scanning, credential attacks, and exploitation attempts. In this exercise it was a temporary test rule, detected by policy and removed; it is not evidence of a production service exposed to the internet.
- **Local health service:** A healthy response confirms that the local process answered the health request. A listener on `127.0.0.1` confirms loopback binding and does not establish public reachability.

### Finding

Keep default-deny network controls, restrict administrative access to approved management sources, remove temporary rules after testing, and verify the resulting policy state.

### Evidence

**Compute, network and Linux evidence**

[![Lab 2 compute and network practical evidence 1](../assets/screenshots/NL1-L2.png)](../assets/screenshots/NL1-L2.png)

[![Lab 2 compute and network practical evidence 2](../assets/screenshots/NL2-L2.png)](../assets/screenshots/NL2-L2.png)

[![Lab 2 compute and network practical evidence 3](../assets/screenshots/NL3-L2.png)](../assets/screenshots/NL3-L2.png)

[![Lab 2 compute and network practical evidence 4](../assets/screenshots/NL4-L2.png)](../assets/screenshots/NL4-L2.png)

[![Lab 2 compute and network practical evidence 5](../assets/screenshots/NL5-L2.png)](../assets/screenshots/NL5-L2.png)

[![Lab 2 compute and network practical evidence 6](../assets/screenshots/NL6-L2.png)](../assets/screenshots/NL6-L2.png)

[![Lab 2 compute and network practical evidence 7](../assets/screenshots/NL7-L2.png)](../assets/screenshots/NL7-L2.png)

## E03 — Storage, integrity, backup, and recovery

### Work performed and observed result

I completed the simulated storage configuration, blob upload, integrity verification, backup creation, VM stop, and restore activities. The inventory identifies storage account `sticdfalab`, with public access disabled and HTTPS-only enabled. The uploaded object is `operations-file`; the recorded SHA-256 is:

`c067bc4c4808c9543f5c295cd5b41364b2705f7e2c6039394230589a1cf934f3`

The backup label was `known-good`. The audit record and screenshots document the backup, VM stop, and restore sequence.

### Explanation

- **Public access disabled:** This reduces the risk of anonymous access to stored objects where public access is not required.
- **HTTPS-only:** Enforcing secure transport helps protect data in transit between a client and a storage endpoint.
- **SHA-256:** A cryptographic digest acts as a content fingerprint. Recomputing and comparing it with the recorded digest helps detect changes to the file, assuming the original digest and verification process are trusted.
- **Backup scope:** The simulator backup snapshots local simulated inventory/state. It is not a full Azure Backup, VM disk snapshot, application-consistent database backup, or independent backup of all blob bytes. A real recovery plan must separately protect configuration, workloads, data, and monitoring definitions, with retention and restore testing.

### Finding

The final simulated storage posture is hardened by disabling public access and enforcing HTTPS-only. Recovery evidence should state precisely what was backed up and what was restored.

### Evidence

**Storage and recovery evidence**

[![Lab 3 storage and recovery practical evidence 1](../assets/screenshots/SBR1-L3.png)](../assets/screenshots/SBR1-L3.png)

[![Lab 3 storage and recovery practical evidence 2](../assets/screenshots/SBR2-L3.png)](../assets/screenshots/SBR2-L3.png)

[![Lab 3 storage and recovery practical evidence 3](../assets/screenshots/SBR3-L3.png)](../assets/screenshots/SBR3-L3.png)

[![Lab 3 storage and recovery practical evidence 4](../assets/screenshots/SBR4-L3.png)](../assets/screenshots/SBR4-L3.png)

[![Lab 3 storage and recovery practical evidence 5](../assets/screenshots/SBR5-L3.png)](../assets/screenshots/SBR5-L3.png)

[![Lab 3 storage and recovery practical evidence 6](../assets/screenshots/SBR6-L3.png)](../assets/screenshots/SBR6-L3.png)

## E04 — Monitoring, audit, and assurance

### Work performed and observed result

I configured the `high-cpu` rule for metric `cpu_percent` with a threshold of 85. The later monitoring screenshots show four synthetic samples:

| Resource | CPU sample | Evaluation |
|---|---:|---|
| vm-demo | 32% | Below threshold |
| vm-demo | 86% | Alert |
| vm-demo | 94% | Alert |
| storage-demo | 8% | Below threshold |

The two `vm-demo` samples at 86% and 94% exceeded the threshold and generated alerts. The audit evidence includes the RBAC denial, resource-group lock/unlock, VM lifecycle, NSG changes and tests, blob upload, backup creation, VM stop/restore, and monitoring rule/sample operations.

### Evidence chronology and integrity

The generated JSON report was created at **2026-11-29 11:34:50 UTC** and records `alerts_defined: {}`. The monitoring rule was recreated later at approximately **12:07:22 UTC**, and the sample operation occurred at **12:07:30 UTC**. The later screenshots show the two resulting alerts. The earlier JSON is retained unchanged and is not represented as containing the later monitoring configuration.

### Explanation

- **Threshold interpretation:** A sample alerts only when it exceeds the configured threshold. Here 86% and 94% exceed 85%; 32% and 8% do not.
- **Synthetic metrics:** These are simulator-generated readings, not Azure Monitor telemetry from a real VM.
- **Audit trail:** Audit records support reconstruction of who/what operation occurred and in what sequence. They are useful for investigating permission denials, configuration changes, backup/restore activity, and monitoring changes.
- **Change control:** Record the reason, owner, scope, approval, implementation steps, expected impact, and rollback plan before a change. Afterward, verify configuration, policy, logs, alerts, and evidence. Following a restore, verify monitoring rules and other configuration that may post-date the snapshot.

### Finding

Monitoring and audit evidence should be included in recovery validation. A restored resource inventory alone does not prove that alerting, telemetry, and all operational controls have also been restored.

### Evidence

**Monitoring and assurance evidence**

[![Lab 4 monitoring and audit practical evidence 1](../assets/screenshots/MA1-L4.png)](../assets/screenshots/MA1-L4.png)

[![Lab 4 monitoring and audit practical evidence 2](../assets/screenshots/MA2-L4.png)](../assets/screenshots/MA2-L4.png)

[![Lab 4 monitoring and audit practical evidence 3](../assets/screenshots/MA3-L4.png)](../assets/screenshots/MA3-L4.png)

[![Lab 4 monitoring and audit practical evidence 4](../assets/screenshots/MA4-L4.png)](../assets/screenshots/MA4-L4.png)

[![Lab 4 monitoring and audit practical evidence 5](../assets/screenshots/MA5-L4.png)](../assets/screenshots/MA5-L4.png)

[![Lab 4 monitoring and audit practical evidence 6](../assets/screenshots/MA6-L4.png)](../assets/screenshots/MA6-L4.png)

[![Lab 4 monitoring and audit practical evidence 7](../assets/screenshots/MA7-L4.png)](../assets/screenshots/MA7-L4.png)

[![Lab 4 monitoring and audit practical evidence 8](../assets/screenshots/MA8-L4.png)](../assets/screenshots/MA8-L4.png)

[![Lab 4 monitoring and audit practical evidence 9](../assets/screenshots/MA9-L4.png)](../assets/screenshots/MA9-L4.png)

## Risk assessment

| ID | Risk | Likelihood | Impact | Score | Recommended treatment |
|---|---|---:|---:|---:|---|
| R-001 | Subscription-scope Owner privilege requires strict protection | 3 | 5 | 15 | Apply least privilege and periodically review privileged assignments. |
| R-002 | SSH is allowed from the full lab subnet rather than one management host | 2 | 4 | 8 | Restrict SSH to trusted management IPs and review NSG rules. |
| R-003 | Resource group is currently unlocked | 3 | 3 | 9 | Apply a suitable CanNotDelete lock to protected production resource groups. |
| R-004 | Restoring an older snapshot can remove later configuration | 3 | 4 | 12 | Back up current configuration and validate recovery scope. |
| R-005 | Monitoring definitions may be absent after restoring older state | 3 | 3 | 9 | Include alert rules in recovery procedures and verify them after restore. |

Scores are indicative likelihood × impact estimates, not measured probabilities. R-004 and R-005 are related consequences of the same snapshot-age issue and should be considered together to avoid double-counting. The SSH subnet is a private lab range; it must not be described as public internet exposure.

## Cross-lab recommendations

1. Apply least privilege and periodically review high-impact role assignments.
2. Protect important resource groups with suitable locks and governance policies.
3. Keep administrative network access narrow and remove temporary broad rules.
4. Disable public storage access where it is not required and enforce secure transport.
5. Back up configuration and data according to their separate recovery requirements.
6. Test restores and verify security controls, alert rules, telemetry, and audit visibility afterward.
7. Preserve evidence with filenames, timestamps, and hashes, while excluding credentials and secrets from public repositories.

## Conclusion

The four practical labs provided evidence of work with selected cloud-operations concepts: governance and RBAC, compute lifecycle, network access decisions, storage controls, integrity checking, backup and restore, monitoring thresholds, audit review, and risk assessment. All results are bounded by the supplied offline simulator and localhost Linux environment. They demonstrate practical work in that teaching environment, not deployment or operation of real Microsoft Azure services.
