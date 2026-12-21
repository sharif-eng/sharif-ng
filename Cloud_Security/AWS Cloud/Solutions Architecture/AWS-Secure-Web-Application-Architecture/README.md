# AWS Secure Web Application Architecture

<p align="center">
  <img src="https://img.shields.io/badge/ICDFA-CCSE%20Programme-5C2D91?style=for-the-badge" alt="ICDFA programme" />
  <img src="https://img.shields.io/badge/AWS-Solutions%20Architecture-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS solutions architecture" />
  <img src="https://img.shields.io/badge/Focus-Secure%20Design-2EA44F?style=for-the-badge" alt="Secure design" />
  <img src="https://img.shields.io/badge/Status-Design%20in%20Progress-E3B341?style=for-the-badge" alt="Design in progress" />
</p>

<sub>ICDFA Cloud Security Engineering | AWS Architecture stage</sub>

## 1. Executive summary

This project develops a reference architecture for hosting a small, internet-facing web application on AWS. The design focuses on a secure, resilient, and cost-conscious baseline that can be reviewed against the AWS Well-Architected Framework.

This is a proposed architecture for a learning scenario. It is not a deployed production environment, a client engagement, or a completed enterprise architecture review.

## 2. Problem statement

A small organisation needs to publish a web application to internet users while keeping application compute, data stores, and object storage protected from direct public access. The design should provide controlled ingress, private application tiers, managed data protection, centralised audit visibility, and a recovery approach.

## 3. Assumptions and scope

- The workload is a modest web application with a browser-based interface and an application/API tier.
- Users access the application over HTTPS.
- The workload initially has moderate traffic and does not require multi-region active-active operation.
- The design uses one AWS Region and spans at least two Availability Zones for key production tiers.
- The application is assumed to support deployment on Amazon EC2; containerisation is outside the initial scope.
- No real customer data, credentials, or organisation-specific configuration are used.

## 4. Proposed logical architecture

```text
Internet users
     |
Route 53 (DNS)
     |
CloudFront + AWS WAF
     |
Application Load Balancer (public subnets, 2 AZs)
     |
EC2 application tier (private subnets, 2 AZs)
     |                 |
     |                 +---- S3 (private objects, via IAM role)
     |
Amazon RDS (private database subnets, 2 AZs)
     
Security and operations:
IAM roles | KMS | CloudTrail | CloudWatch | AWS Config
GuardDuty | Systems Manager | AWS Backup
```

The diagram is logical rather than a deployment artifact. Exact subnet CIDRs, instance sizes, database engine, retention periods, and service quotas will be selected during implementation planning.

## 5. Component choices and rationale

| Component | Proposed role | Rationale |
|---|---|---|
| Amazon Route 53 | DNS | Managed DNS and health-check integration where needed |
| Amazon CloudFront | Edge delivery | Terminates user-facing delivery close to users and can protect the origin |
| AWS WAF | Web request filtering | Apply managed protections and workload-specific rules before requests reach the application |
| Application Load Balancer | HTTPS ingress and distribution | Central entry point; forwards only to registered application targets |
| Amazon VPC | Network boundary | Isolate the workload in a dedicated network |
| Public subnets | Load balancer placement | Keep internet-facing resources limited to the ingress tier |
| Private application subnets | Application compute | Avoid direct internet exposure of application instances |
| Private database subnets | RDS | Keep database endpoints off public networks |
| Amazon EC2 | Application runtime | Flexible compute choice for the assumed application |
| Amazon RDS Multi-AZ | Relational database | Managed database operations and Availability Zone resilience |
| Amazon S3 | Object storage | Store static assets, uploads, and backups with private access by default |
| IAM roles | Workload identity | Grant application components only the permissions they require |
| AWS KMS | Key management | Manage encryption keys for supported services and sensitive data |
| CloudTrail | API audit history | Record account activity for investigation and governance |
| CloudWatch | Metrics, logs, alarms | Monitor workload health and operational signals |
| AWS Config | Configuration tracking | Evaluate and track resource configuration changes |
| GuardDuty | Threat detection | Identify suspicious activity from supported AWS data sources |
| Systems Manager | Instance administration | Prefer managed access over publicly exposed administrative ports |
| AWS Backup | Backup management | Define and monitor backup policies for supported resources |

## 6. Network and access design

- Use a dedicated VPC with non-overlapping CIDR space.
- Spread the load balancer and application tier across at least two Availability Zones.
- Place the load balancer in public subnets and application instances in private subnets.
- Place the database in isolated/private database subnets with no direct internet route.
- Permit inbound HTTPS to the load balancer only.
- Permit application traffic from the load balancer security group to the application security group on the application listener port.
- Permit database traffic only from the application security group to the database listener port.
- Do not expose SSH or RDP to the internet. Use Systems Manager where supported and appropriately configured.
- Give the application an IAM role rather than embedding access keys in code or configuration.

Security groups should reference the source security group where practical instead of broad CIDR ranges. Network ACLs may provide an additional subnet-level control, but they do not replace security groups or application authorisation.

## 7. Data protection

- Require HTTPS for user-facing traffic and secure service-to-service connections.
- Enable encryption at rest for RDS, EBS volumes, and S3 objects.
- Use KMS keys where central key policy, auditability, or key separation requirements justify them.
- Keep S3 Block Public Access enabled unless a documented use case requires a carefully scoped exception.
- Use bucket policies and IAM policies with least-privilege permissions.
- Consider database backups, point-in-time recovery, and tested restoration procedures.
- Define data classification, retention, and deletion requirements before production use.

## 8. Availability, recovery, and operations

- Use multiple Availability Zones for the load balancer and application tier.
- Select RDS Multi-AZ based on availability requirements and budget.
- Define recovery time objective (RTO) and recovery point objective (RPO) with the application owner; do not assume targets without business input.
- Configure health checks and alarms for application and infrastructure signals.
- Establish backup schedules and retention based on business requirements.
- Test restoration, not just backup-job completion.
- Document deployment, patching, incident response, and change-management procedures.

Multi-AZ improves availability within a Region; it is not a substitute for a separately designed regional disaster-recovery strategy.

## 9. Security controls and threat considerations

| Threat or failure mode | Design response |
|---|---|
| Unauthorised internet access to compute | Private application subnets and load-balancer-only ingress |
| Database exposure | Private database subnets and narrowly scoped security groups |
| Stolen application credentials | IAM roles, least privilege, and rotation/review processes |
| Web-layer attacks | AWS WAF managed and custom rules, with tuning and monitoring |
| Public object exposure | S3 Block Public Access, private bucket policies, and access review |
| Data disclosure | Encryption in transit and at rest; access controls |
| Unnoticed account changes | CloudTrail, AWS Config, and alerting |
| Compromised instance | GuardDuty findings, Systems Manager controls, patching, and incident procedures |
| Accidental deletion or corruption | Versioning where appropriate, backups, and restore testing |
| Availability Zone failure | Multi-AZ placement for supported components |

These are proposed controls. Their effectiveness depends on correct configuration, monitoring, and operational response.

## 10. Well-Architected review

| Pillar | Design considerations |
|---|---|
| Operational excellence | Infrastructure and application monitoring, runbooks, change control, and automation in a later phase |
| Security | Least privilege, private tiers, encryption, logging, threat detection, and layered ingress protection |
| Reliability | Multi-AZ deployment, health checks, backups, and recovery testing |
| Performance efficiency | CloudFront caching, right-sized compute, database monitoring, and load testing |
| Cost optimisation | Start with measured capacity, review data transfer and logging costs, and use scaling where justified |
| Sustainability | Avoid idle resources, right-size capacity, and use managed services where they reduce operational overhead |

## 11. Alternatives considered

### Public application instances

Rejected for the baseline design because direct internet exposure of each application instance increases the attack surface and complicates ingress control. A load balancer provides a more controlled entry point.

### Public database endpoint

Rejected because the database does not need direct internet access. Application-to-database communication can remain inside the VPC.

### Single Availability Zone

Lower cost for a small lab, but weaker availability. It may be acceptable for a non-production demonstration; the proposed production-oriented baseline uses multiple Availability Zones for key tiers.

### Multi-region deployment

Not included initially. It adds cost and operational complexity and should be justified by explicit recovery objectives and business requirements.

## 12. Cost considerations

No cost estimate is claimed at this design stage. Actual cost depends on Region, instance and database sizing, traffic, data transfer, CloudFront requests, WAF rules, log ingestion and retention, backup storage, and NAT Gateway usage.

Before implementation:
1. Select a Region and workload profile.
2. Estimate baseline and peak usage with the AWS Pricing Calculator.
3. Compare NAT Gateway costs with alternatives appropriate to the required egress pattern.
4. Set AWS Budgets and cost alerts.
5. Review logs and backup retention to avoid uncontrolled storage growth.

## 13. Implementation and validation plan

1. Confirm requirements, data classification, RTO/RPO, and expected traffic.
2. Define VPC CIDRs, subnet layout, route tables, and security-group flows.
3. Build the network foundation.
4. Deploy the load balancer and a test application tier.
5. Add the private database and application IAM role.
6. Configure S3, encryption, logging, and backup controls.
7. Add CloudFront, WAF, CloudTrail, CloudWatch, Config, and GuardDuty as appropriate.
8. Validate that only intended ports and paths are reachable.
9. Test denied access to the database and private S3 objects from unauthorised contexts.
10. Test application health, failover behaviour, alerting, backup, and restoration.
11. Record actual costs and revise sizing.

## 14. Open decisions

- Which AWS Region and application runtime will be used?
- What are the business-approved RTO and RPO?
- What data classification and retention rules apply?
- Is a NAT Gateway required, and what outbound access does the application need?
- Which database engine and sizing match the application?
- What is the expected traffic profile?
- Which controls must be implemented in the first lab iteration versus later production phases?

## 15. Project status and evidence

**Status: Architecture design in progress.**

The logical design, assumptions, service choices, security rationale, alternatives, and validation plan are documented. The architecture has not yet been deployed or tested.

Evidence to add:
- Architecture diagram
- Subnet and route-table plan
- Security-group rule matrix
- IAM role and policy examples
- Cost estimate with assumptions
- Validation results and screenshots after implementation

## References

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS Security Pillar](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/welcome.html)
- [Amazon VPC documentation](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)
- [Elastic Load Balancing documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [Amazon RDS Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [AWS Pricing Calculator](https://calculator.aws/)

## Author

**Angole Sharif Abubakar**  
Cybersecurity | Cloud Security Engineering