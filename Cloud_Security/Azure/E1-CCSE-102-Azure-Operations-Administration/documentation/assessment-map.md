# Practical Lab Reports

This document provides the reporting structure for the four CCSE-102 practical labs. Each section will describe the work I carried out, the configuration and tests I performed, the results I observed, and the evidence that supports my findings. It is a record of completed work, not a set of instructions for someone else to follow.

The supplied assessment guides remain the authority for the required tasks and marking criteria. I will use them to verify coverage, while writing the report in my own words and in the past tense. Any result not yet supported by evidence will remain clearly marked for review.

## E01 - Governance and RBAC

### Objective
The objective of this lab was to examine how governance controls and role-based access control could be applied to manage resources and enforce least-privilege access in the supplied environment.

### Work carried out
I documented the governance and access-control configuration I created, including the resource scope, tags, role assignment, and any policy or lock settings required by the assessment. I also described the access checks I performed, including both permitted and denied actions.

### Results and verification
I recorded the actual outcomes returned by the simulator and compared them with the expected behaviour in the assessment guide. I used the relevant audit or simulator output to support the conclusions.

### Evidence
Evidence references: [Add the verified E01 screenshot and output filenames.]

### Challenges and lessons learned
[Describe any issue encountered, how it was investigated or resolved, and what the exercise demonstrated about governance, RBAC scope, and least privilege.]

## E02 - Compute and Network

### Objective
The objective of this lab was to practise compute-resource administration and network access control, and to verify the operation of the local Linux health service where required.

### Work carried out
I documented the compute lifecycle actions and network security rules I configured. I explained the traffic paths I permitted or restricted, any risky rule I identified, and the remediation I applied. I also recorded how I started and checked the local health service.

### Results and verification
I reported the observed results of the VM or compute checks, network allow/deny tests, and health-service checks. I included the actual responses and command output rather than assuming that a configuration change had succeeded.

### Evidence
Evidence references: [Add the verified E02 screenshot and output filenames.]

### Challenges and lessons learned
[Describe any issue encountered, how it was resolved, and what the exercise demonstrated about compute operations, network exposure, and service verification.]

## E03 - Storage and Recovery

### Objective
The objective of this lab was to assess storage configuration and data-protection controls, and to demonstrate backup, recovery, and data-integrity checks.

### Work carried out
I described the storage settings and access controls I configured, the sample data I used, and the backup and restore operations I performed. I recorded the integrity-check method, including the hashes or other verification values produced by the exercise.

### Results and verification
I compared the observed storage configuration with the required security settings and reported whether the restored data passed the integrity checks. Any difference, failed operation, or limitation is documented rather than omitted.

### Evidence
Evidence references: [Add the verified E03 screenshot and output filenames.]

### Challenges and lessons learned
[Describe any issue encountered, how it was investigated or resolved, and what the exercise demonstrated about storage hardening, recoverability, and integrity.]

## E04 - Monitoring and Assurance

### Objective
The objective of this lab was to configure and assess monitoring and alerting, investigate recorded activity, and use the available evidence to evaluate operational risks.

### Work carried out
I documented the monitoring configuration and alert conditions I created, the events or conditions I tested, and the audit records I examined. I also explained how I identified and assessed the risks recorded in the risk register.

### Results and verification
I reported the alerts and audit events actually observed, including relevant timestamps and supporting output. I described the generated assessment report and its integrity check, where completed, and noted any gaps in the available monitoring evidence.

### Evidence
Evidence references: [Add the verified E04 screenshot and output filenames.]

### Challenges and lessons learned
[Describe any issue encountered, how it was investigated or resolved, and what the exercise demonstrated about monitoring, auditability, and assurance.]

## Cross-lab reflection

[Summarise the main operational and security lessons from the four labs. Explain how governance, network controls, storage protection, recovery, monitoring, and audit evidence complement one another. Distinguish clearly between behaviour demonstrated by the offline simulator and checks performed by the local Linux service.]

## Reporting and evidence notes

- All statements about completed work must be supported by the actual screenshots, command output, audit records, or generated files.
- Evidence filenames should be referenced consistently, for example `E01-01-resource-tags.png`.
- Where a test failed or behaved unexpectedly, report the outcome and explain the investigation. Do not silently convert a failed test into a success.
- The offline simulator is not a live Microsoft Azure tenant. Simulated results must be identified as such.
- Replace every bracketed placeholder with verified findings before treating this document as a completed report.
