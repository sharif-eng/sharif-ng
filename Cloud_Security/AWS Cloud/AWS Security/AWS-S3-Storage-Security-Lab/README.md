# AWS S3 Storage Security Lab

<p align="center">
  <img src="https://img.shields.io/badge/ICDFA-CCSE%20Programme-5C2D91?style=for-the-badge" alt="ICDFA programme" />
  <img src="https://img.shields.io/badge/AWS-S3%20Storage-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS S3 storage" />
  <img src="https://img.shields.io/badge/Focus-Cloud%20Security-2EA44F?style=for-the-badge" alt="Cloud security" />
  <img src="https://img.shields.io/badge/Status-In%20Progress-E3B341?style=for-the-badge" alt="In progress" />
</p>

## Project overview

This project documents practical work with Amazon S3 and examines how storage configuration affects confidentiality, integrity, and availability. It is part of the AWS security work I am doing within the ICDFA Cloud Security Engineering programme.

The lab builds on configuring an S3 static website and reviewing bucket access policies. It distinguishes a learning configuration that exposes website content publicly from a more secure production design.

## Objectives

- Configure an S3 bucket for static website hosting in a controlled lab.
- Understand bucket policies and the difference between bucket-level and account-level Block Public Access settings.
- Review the risks of granting public read access.
- Examine encryption at rest, versioning, logging, and access-management options.
- Compare direct S3 website hosting with a private S3 origin behind Amazon CloudFront.
- Record validation steps and security trade-offs.

## Lab scope and status

**Status: Practical lab and security review in progress.**

The hands-on work includes S3 static website hosting and reviewing/configuring bucket access policies. The sections below describe the security controls to assess and validate; they should not be read as confirmation that every control has already been implemented.

No production data or organisational resources are used in this project.

## Architecture options

### Learning configuration: S3 website endpoint

The S3 static website endpoint can serve public website files. This is useful for learning how website hosting and bucket policies work, but it requires public access to the website objects. Public access should be limited to a dedicated bucket containing only intentionally public content.

### Preferred production pattern: private S3 origin with CloudFront

For a production static website, the preferred design is to keep the S3 bucket private and use Amazon CloudFront with Origin Access Control (OAC) to retrieve objects. This avoids making the bucket itself publicly readable and provides a controlled distribution layer.

## Security review

| Area | What to examine | Security rationale |
|---|---|---|
| Block Public Access | Account and bucket settings | Prevent accidental public exposure |
| Bucket policy | Principals, actions, resources, conditions | Apply least privilege and avoid broad grants |
| Encryption at rest | SSE-S3 or SSE-KMS configuration | Protect stored objects |
| TLS in transit | Require secure transport in bucket policy | Prevent requests over unencrypted connections |
| Versioning | Whether recovery from overwrite or deletion is needed | Improve recoverability |
| Logging and audit | CloudTrail data events and relevant access logs | Support investigation and accountability |
| Access identity | IAM roles and policies | Avoid unnecessary long-lived credentials |
| Object ownership | Object Ownership settings | Keep access administration predictable |

## Important design decisions

1. **Do not make a bucket public by default.** Public read access is only appropriate for a deliberate public-content use case.
2. **Separate the learning bucket from production data.** The lab should contain only test files.
3. **Prefer CloudFront with OAC for a production static site.** The origin bucket can remain private while CloudFront serves the content.
4. **Use least privilege.** Restrict principals, actions, and resource ARNs to the required scope.
5. **Require HTTPS.** Deny requests where the transport-security condition indicates an insecure connection.
6. **Choose encryption based on requirements.** SSE-S3 is a straightforward baseline; SSE-KMS can provide additional key-management controls where needed.

## Validation plan

- Confirm the intended website content loads through the selected delivery path.
- Test that unauthorised principals cannot list or retrieve private objects.
- Review the effective Block Public Access settings.
- Inspect the bucket policy for wildcard principals and unnecessarily broad actions.
- Confirm encryption settings for newly uploaded objects.
- If versioning is enabled, test recovery from an overwritten test object.
- Review audit-event configuration and confirm expected events are recorded.

Record actual results, screenshots, and any deviations in the evidence section after completing each test. Do not mark a control as verified until it has been tested.

## Evidence

Evidence to add as the lab progresses:

- S3 bucket properties and static website configuration
- Bucket policy review
- Block Public Access settings
- Encryption configuration
- CloudFront origin and OAC configuration, if implemented
- Access-control validation results

No screenshots are included yet.

## Limitations and next steps

This is a learning lab, not a production security assessment. CloudFront, OAC, encryption, logging, and recovery controls must be implemented and tested before they can be reported as completed outcomes.

Next: complete the control checks, capture evidence, and record the actual configuration and test results.

## References

- [Amazon S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Blocking public access to Amazon S3 storage](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)
- [Using CloudFront with an Amazon S3 origin](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistS3AndCustomOrigins.html)
- [Using Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)

## Author

**Angole Sharif Abubakar**  
Cybersecurity | Cloud Security Engineering