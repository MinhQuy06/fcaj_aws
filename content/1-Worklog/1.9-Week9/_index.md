---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

* Implement full-stack observability using Amazon CloudWatch Metrics, Log Groups, Logs Insights, Composite Alarms, Dashboards, and CloudWatch Agent.
* Establish governance and compliance auditing using AWS CloudTrail (Management and Data Events) alongside AWS Config rules.
* Master cryptographic data protection with AWS KMS Customer Managed Keys (CMKs), Envelope Encryption, Key Policies, and automatic rotation.
* Eliminate hardcoded application secrets by comparing and implementing AWS Secrets Manager vs. AWS Systems Manager Parameter Store.
* Harden external perimeters using AWS Certificate Manager (ACM), AWS WAF (Managed Rules and Rate Limiting), AWS Shield, Amazon GuardDuty, and Security Hub.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon CloudWatch metrics, logs analytics, and proactive alerting: <br>&emsp; + Default AWS Metrics vs. Custom Metrics and Unified CloudWatch Agent (EC2 RAM & Disk metrics) <br>&emsp; + CloudWatch Log Groups, retention policies (preventing infinite log storage cost), and Logs Insights query syntax <br>&emsp; + Metric Alarms, Composite Alarms (AND/OR alarm reduction), and operational Dashboards <br> - **Practice:** <br>&emsp; + Create a unified CloudWatch Dashboard combining ALB HTTP `5xx`, TargetResponseTime, and Compute CPU metrics <br>&emsp; + Configure Metric Alarms (`HTTPCode_ELB_5XX_Count >= 5` and `CPUUtilization >= 80%`) routed to an SNS topic <br>&emsp; + Run CloudWatch Logs Insights queries calculating top error endpoints and p95 latency percentiles | 11/23/2026 | 11/23/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn AWS CloudTrail auditing and AWS Config compliance tracking: <br>&emsp; + CloudTrail Management Events (control plane API calls) vs. Data Events (S3 object/Lambda invocations) <br>&emsp; + Multi-Region Trail with Log File Integrity Validation (`SHA-256` digest) stored in an immutable S3 archive <br>&emsp; + AWS Config configuration timeline snapshots and Managed Rules (detecting unencrypted EBS or public S3) <br> - **Practice:** <br>&emsp; + Inspect recent IAM, EC2, and S3 control-plane API calls in CloudTrail Event History (`EventName`, `SourceIP`, `UserIdentity`) <br>&emsp; + Create a Multi-Region CloudTrail delivering logs to a dedicated encrypted S3 bucket with Log File Validation enabled <br>&emsp; + Review AWS Config compliance rule evaluations (`s3-bucket-public-read-prohibited`, `encrypted-volumes`) | 11/24/2026 | 11/24/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn AWS KMS cryptography, Envelope Encryption, and Key Policies: <br>&emsp; + AWS Owned vs. AWS Managed (`aws/s3`) vs. Customer Managed Keys (CMK) control and cross-account sharing <br>&emsp; + Envelope Encryption workflow (`GenerateDataKey` producing plaintext + encrypted Data Encryption Key) <br>&emsp; + Key Policy root/admin vs. key-user separation, IAM Policy interaction, and Automatic Annual Key Rotation <br> - **Practice:** <br>&emsp; + Create a Symmetric Customer Managed Key (`alias/fcaj-data-kms`) with Automatic Key Rotation enabled <br>&emsp; + Author a Key Policy separating Key Administrators (`kms:*` admin only) from application IAM Roles (`kms:Decrypt`, `kms:GenerateDataKey`) <br>&emsp; + Enforce default SSE-KMS encryption on a test S3 bucket and verify object encryption metadata via `aws s3api head-object` | 11/25/2026 | 11/25/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Secrets Management: AWS Secrets Manager vs. SSM Parameter Store: <br>&emsp; + AWS Secrets Manager automated secret rotation via Lambda, native RDS integration, and per-secret pricing <br>&emsp; + SSM Parameter Store Standard (`4 KB`, free) vs. Advanced (`8 KB`, TTL policies) with `SecureString` KMS encryption <br>&emsp; + Runtime retrieval caching patterns in Lambda/ECS tasks to reduce API latency and cost <br> - **Practice:** <br>&emsp; + Store database host, port, username, and password as a JSON secret in AWS Secrets Manager encrypted with the CMK <br>&emsp; + Store non-secret environment flags in SSM Parameter Store and sensitive API keys as `SecureString` <br>&emsp; + Retrieve credentials programmatically inside a Python/Lambda test script via IAM Role (`secretsmanager:GetSecretValue`) | 11/26/2026 | 11/26/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn Perimeter Defense: ACM, AWS WAF, Shield, GuardDuty, and Security Hub: <br>&emsp; + AWS Certificate Manager (ACM) DNS-validated TLS certificates with automatic renewal for CloudFront/ALB <br>&emsp; + AWS WAF Web ACLs: `AWSManagedRulesCommonRuleSet` (OWASP Top 10), SQLi/XSS rules, Geo-blocking, and Rate Limiting <br>&emsp; + AWS Shield Standard (free Layer 3/4 DDoS) vs. Shield Advanced, Amazon GuardDuty (ML threat detection), and Security Hub <br> - **Practice:** <br>&emsp; + Build an AWS WAFv2 Web ACL combining `AWSManagedRulesCommonRuleSet` with a Rate-Based Rule (`100` requests/5 min per IP) <br>&emsp; + Associate the Web ACL with an ALB or CloudFront distribution and verify blocking (`403 Forbidden`) via simulated burst/SQLi requests <br>&emsp; + Clean up CloudTrail S3 logs, WAF Web ACL, Secrets Manager secrets (schedule deletion), and schedule CMK deletion | 11/27/2026 | 11/27/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 9 Achievements:

* **Observability with Amazon CloudWatch:**
  * Built comprehensive telemetry across infrastructure and application tiers:
    * Configured Unified CloudWatch Dashboards tracking ALB HTTP `5xx`/`4xx` counts, target response latency, and compute utilization
    * Defined Log Group retention policies (`14–30` days for dev/staging) instead of infinite retention to control log storage expenses
    * Queried structured JSON logs via CloudWatch Logs Insights (`fields`, `filter`, `stats count() by path`, `sort`) to calculate p95 latency and top error routes
    * Created Metric Alarms (`HTTPCode_ELB_5XX_Count >= 5`, `CPUUtilization >= 80%`) and Composite Alarms reducing alert fatigue via SNS routing
  * Planned OS-level telemetry beyond hypervisor metrics:
    * Documented Unified CloudWatch Agent configuration collecting guest OS Memory (`mem_used_percent`) and Disk (`disk_used_percent`) metrics unavailable by default

* **Auditing & Governance (CloudTrail & AWS Config):**
  * Established immutable accountability and continuous configuration compliance:
    * Distinguished CloudTrail Management Events (control-plane API activity: `EventName`, `SourceIPAddress`, `UserIdentity`) from high-volume Data Events (`s3:GetObject`, `lambda:InvokeFunction`)
    * Deployed a Multi-Region CloudTrail delivering encrypted logs to S3 with SHA-256 Log File Integrity Validation enabled to detect post-delivery tampering
    * Leveraged AWS Config timeline snapshots and Managed Rules (`s3-bucket-public-read-prohibited`, `encrypted-volumes`) to flag configuration drift automatically

* **Cryptography & Secrets Management (KMS, Secrets Manager, Parameter Store):**
  * Implemented Envelope Encryption and Least Privilege key governance:
    * Distinguished AWS Owned, AWS Managed (`aws/s3`), and Customer Managed Keys (CMK) for cross-account sharing and granular rotation control
    * Applied KMS Envelope Encryption (`kms:GenerateDataKey` yielding a plaintext Data Encryption Key for fast local ciphering alongside an encrypted DEK stored with payload)
    * Created a Symmetric Customer Managed Key (`alias/fcaj-data-kms`) with Automatic Annual Key Rotation and strict Key Policy separation between Key Administrators and Key Users
    * Configured S3 SSE-KMS encryption and verified KMS Key ARN enforcement in object metadata via `aws s3api head-object`
  * Eliminated plaintext credentials from source code and configuration files:
    * Contrasted AWS Secrets Manager (automated Lambda rotation, RDS native integration, `$0.40/secret/month`) against SSM Parameter Store (Standard `4 KB` free parameters vs. Advanced `8 KB` + `SecureString` KMS encryption)
    * Retrieved structured JSON database secrets programmatically via IAM Role (`secretsmanager:GetSecretValue`) with in-memory runtime caching and enforced 7–30 day recovery windows on deletion

* **Perimeter & Threat Defense (ACM, AWS WAF, Shield, GuardDuty, Security Hub):**
  * Hardened edge and application endpoints against volumetric and Layer 7 attacks:
    * Understood ACM DNS validation (`CNAME` record in Route 53) for zero-cost auto-renewed TLS certificates on CloudFront (`us-east-1`) and Regional ALBs
    * Built and tested an AWS WAFv2 Web ACL enforcing `AWSManagedRulesCommonRuleSet` (OWASP Top 10), SQLi/XSS rules, and a Rate-Based Rule (`100` req/5 min/IP) returning `403 Forbidden` on simulated floods
    * Mapped threat detection layers: AWS Shield Standard (automatic Layer 3/4 DDoS mitigation) vs. Shield Advanced, Amazon GuardDuty (ML anomaly detection over CloudTrail, DNS, and VPC Flow Logs), and Security Hub (CIS/AWS Foundational Security Best Practices aggregation)
  * Applied defense-in-depth cleanups and security baseline hygiene:
    * Scheduled KMS CMK deletion (7-day minimum waiting window), purged Secrets Manager test secrets, and removed temporary CloudTrail S3 log archives

* **Key Takeaways:**
  * Integrated full-stack observability (CloudWatch), forensic auditability (CloudTrail/Config), encryption/secrets hygiene (KMS/Secrets Manager), and Layer 7 edge protection (WAF/ACM)
  * Eliminated single points of security blindness—knowing who called an API, how secrets are rotated, and how malicious HTTP traffic is blocked before reaching compute tiers
  * Established disciplined cleanup procedures for KMS CMKs (minimum 7-day pending deletion) and Secrets Manager recovery windows
  * Prepared production security and observability standards to codify entirely through Infrastructure as Code and CI/CD pipelines in Week 10
