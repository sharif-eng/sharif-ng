# Assessment Map

This document is the working index for the four CCSE-102 practical labs. The supplied assessment guides remain authoritative for exact steps, required commands, and marking criteria.

## E01 - Governance and RBAC

**Focus:** administrative governance, identity permissions, role scope, least privilege, and auditability.

Record:
- The objective and starting state.
- The roles, scopes, and access decisions actually configured.
- Positive and negative access checks required by the guide.
- Relevant audit or simulator output.
- Any unexpected behaviour and how it was investigated.

## E02 - Compute and Network

**Focus:** compute administration, network access controls, exposure reduction, and local Linux service verification.

Record:
- Resource or instance configuration and lifecycle actions.
- Network rules before and after remediation.
- The rationale for each permitted or restricted traffic path.
- Local health-service startup, status, and response checks where required.
- Evidence that supports each verification claim.

## E03 - Storage and Recovery

**Focus:** storage administration, data protection, backup/recovery behaviour, and integrity.

Record:
- Storage configuration and access controls.
- The data or sample objects used, without publishing sensitive content.
- Backup, restore, or recovery procedure and its observed result.
- Integrity checks and limitations.
- Any recovery gaps or operational risks.

## E04 - Monitoring and Assurance

**Focus:** operational visibility, thresholds, audit investigation, and assurance reporting.

Record:
- Monitoring configuration and the signals being observed.
- Thresholds or alert conditions used.
- The event or condition that was tested.
- Relevant audit trail and investigation findings.
- Risk assessment and recommended operational controls.

## Cross-lab completion review

Before marking a lab complete, confirm that:
- The supplied guide's required tasks have been addressed.
- Commands and outputs are captured accurately.
- Screenshots show the relevant state and are readable.
- The evidence log references the correct files.
- Risks and lessons are based on observed behaviour.
- No secrets or unnecessary personal data are present.

## Important scope note

This assessment uses an offline simulator and a local Linux service. A simulated control should be described as simulated; it must not be represented as a change made in a live Azure tenant.
