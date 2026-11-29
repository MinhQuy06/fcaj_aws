---
title: "Week 12 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

* Master all 6 Pillars of the AWS Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability).
* Evaluate Disaster Recovery (DR) architecture strategies (Backup & Restore, Pilot Light, Warm Standby, Multi-Site Active-Active) against RTO and RPO targets.
* Architect and provision an end-to-end Capstone production blueprint via IaC combining Multi-AZ VPC, private compute/serverless tiers, managed database, CI/CD, observability, and WAF security.
* Conduct a rigorous Well-Architected Design Review and end-to-end functional, security, and failover validation across the Capstone system.
* Execute disciplined FinOps teardown of all billable Capstone resources and consolidate final internship architectural lessons learned.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn the AWS Well-Architected Framework (6 Pillars) and Capstone architecture design: <br>&emsp; + Operational Excellence (IaC, automated CI/CD, runbooks) and Security (IAM Least Privilege, KMS, WAF, Secrets Manager) <br>&emsp; + Reliability (Multi-AZ isolation, self-healing ASG/ECS, health checks) and Performance Efficiency (caching, purpose-built DBs, CloudFront) <br>&emsp; + Cost Optimization (right-sizing, S3 Intelligent-Tiering, PrivateLink) and Sustainability (serverless, Graviton/Fargate utilization) <br> - **Practice:** <br>&emsp; + Draft the complete end-to-end Capstone Architecture Diagram spanning Edge, VPC, Compute, Data, CI/CD, and Observability <br>&emsp; + Define explicit RTO/RPO targets, Least Privilege IAM matrix, and CIDR subnet allocation table <br>&emsp; + Author modular CloudFormation YAML templates provisioning the Capstone 3-tier Multi-AZ VPC, KMS CMK, Secrets Manager, and Isolated RDS/DynamoDB | 12/14/2026 | 12/14/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Disaster Recovery (DR) patterns and deploy Capstone Core + Backend tiers: <br>&emsp; + DR continuum: Backup & Restore (hours RTO/RPO), Pilot Light (tens of minutes), Warm Standby (minutes), Multi-Site Active-Active (near-zero) <br>&emsp; + Integrating VPC Endpoints (S3/DynamoDB Gateway + Secrets Manager/ECR Interface considerations), Secrets Manager, and ALB `ip`/Lambda backends <br>&emsp; + Automated health probes and zero-downtime deployment verification <br> - **Practice:** <br>&emsp; + Deploy Capstone IaC network and database stacks via CloudFormation Change Sets <br>&emsp; + Deploy the Backend microservice (ECS Fargate behind Public ALB in Private App Subnets or API Gateway + Lambda) wired to Secrets Manager + RDS/DynamoDB <br>&emsp; + Verify database connectivity, API CRUD operations, and private S3 access end-to-end | 12/15/2026 | 12/15/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Edge Delivery, Perimeter Security, and CI/CD integration for Capstone: <br>&emsp; + Protecting CloudFront + OAC static frontend and ALB/API origins with AWS WAF Managed Rules + Rate Limiting <br>&emsp; + Automating frontend/backend release cycles via CodePipeline + CodeBuild connected to GitHub <br>&emsp; + Unified CloudWatch Dashboards, Alarms (`5xx`, latency, CPU/DLQ), and CloudTrail auditability <br> - **Practice:** <br>&emsp; + Deploy the static Frontend to private S3 behind CloudFront + Origin Access Control (OAC) <br>&emsp; + Attach an AWS WAFv2 Web ACL (`AWSManagedRulesCommonRuleSet` + Rate Limit) and wire a CodePipeline to deploy updates automatically <br>&emsp; + Configure a unified CloudWatch Capstone Dashboard and SNS alert topic for `5xx` and utilization thresholds | 12/16/2026 | 12/16/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Well-Architected Review methodology and end-to-end validation testing: <br>&emsp; + Evaluating workloads in AWS Well-Architected Tool to surface High Risk Issues (HRIs) and Medium Risk Issues (MRIs) <br>&emsp; + Validating security isolation (block direct DB/S3 public access, IMDSv2, WAF blocking rules) and resilience (auto-healing/scaling) <br>&emsp; + Documenting trade-offs, bottlenecks, and remediation backlog for production readiness <br> - **Practice:** <br>&emsp; + Run end-to-end validation tests covering HTTPS frontend load, API CRUD persistence, WAF SQLi/rate-limit `403` blocks, and CloudWatch logging <br>&emsp; + Verify database subnet isolation and S3 Block Public Access compliance via AWS CLI and Reachability Analyzer <br>&emsp; + Complete a 6-Pillar Well-Architected Review checklist documenting verified strengths and future improvements | 12/17/2026 | 12/17/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn post-demo FinOps teardown discipline and synthesize 12-week internship outcomes: <br>&emsp; + Identifying lingering hourly/monthly cost traps (NAT Gateways, ALBs, RDS instances, Elastic IPs, Secrets Manager, KMS keys, ECR images) <br>&emsp; + Clean reverse-order teardown of IaC stacks and verification via AWS Cost Explorer & Billing Dashboard <br>&emsp; + Structuring portfolio architecture documentation and final FCAJ internship presentation takeaways <br> - **Practice:** <br>&emsp; + Export final architecture diagrams, CloudWatch metrics screenshots, and Capstone test evidence for final reporting <br>&emsp; + Tear down Capstone CloudFormation stacks and CI/CD pipelines in reverse dependency order, then audit active resources across Regions <br>&emsp; + Confirm zero running EC2/ECS/RDS/ALB/NAT Gateway/Elastic IP resources in Cost & Usage / Console inventory | 12/18/2026 | 12/18/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 12 Achievements:

* **AWS Well-Architected Framework & Disaster Recovery Mastery:**
  * Applied all 6 Well-Architected Pillars directly to review and harden the Capstone architecture:
    * **Operational Excellence:** 100% declarative CloudFormation IaC, automated GitHub-to-AWS CodePipeline CI/CD, and structured CloudWatch logging
    * **Security:** Multi-AZ Private/Isolated subnets, Security Group chaining, IAM Least Privilege roles, KMS encryption, Secrets Manager credentials, S3 Block Public Access + CloudFront OAC, and AWS WAF Web ACLs
    * **Reliability:** Multi-AZ deployment across 2 Availability Zones, self-healing ECS Fargate/Lambda/ASG tiers, RDS Multi-AZ automated failover, and CloudWatch Alarms
    * **Performance Efficiency & Cost Optimization:** CloudFront edge caching, S3 Gateway Endpoint bypassing NAT Gateway transfer charges, right-sized compute, and purpose-built data persistence
    * **Sustainability:** Event-driven serverless and right-sized Fargate utilization minimizing idle server capacity
  * Evaluated Disaster Recovery (DR) topologies along cost-vs-RTO/RPO curves:
    * Contrasted `Backup & Restore` (lowest cost, hours RTO/RPO), `Pilot Light` (core DB replicated, compute spun up on failure in tens of minutes), `Warm Standby` (scaled-down live secondary environment, minutes RTO), and `Multi-Site Active-Active` (near-zero downtime at highest cost)

* **End-to-End Capstone Architecture Deployment:**
  * Integrated 11 weeks of AWS building blocks into one cohesive, production-grade Cloud application:
    * Provisioned foundational Multi-AZ 3-tier VPC, KMS CMK, Secrets Manager credentials, and isolated database storage via layered CloudFormation templates and Change Sets
    * Delivered Frontend assets through private S3 + CloudFront OAC and Backend APIs via private compute (`ECS Fargate` behind Public ALB or `API Gateway + Lambda`) with automated CI/CD updates via CodePipeline + CodeBuild
    * Wired unified CloudWatch Dashboards, `5xx`/CPU Metric Alarms to SNS, CloudTrail auditing, and AWS WAF rate-limiting + OWASP Managed Rules
  * Verified operational handoffs between network isolation, identity, and edge routing:
    * Confirmed private compute tiers retrieved database credentials dynamically via IAM Role and communicated with S3 privately over the S3 Gateway Endpoint

* **Well-Architected Design Review & Validation:**
  * Conducted structured AWS Well-Architected Tool review methodology:
    * Assessed workload designs across all 6 Pillars to classify High Risk Issues (HRIs) and Medium Risk Issues (MRIs) with prioritized remediation plans
    * Documented architectural trade-offs justifying Multi-AZ reliability vs. cross-region Active-Active complexity within internship budget constraints
  * Verified functional correctness, defense-in-depth security, and operational observability end-to-end:
    * Confirmed external browsers load Frontend solely via CloudFront HTTPS while direct S3 bucket URLs return `403 AccessDenied`
    * Verified WAF blocks simulated OWASP/rate-burst probes (`403 Forbidden`), DB subnets have zero internet routing paths in Reachability Analyzer, and CloudWatch captures structured API logs and latency metrics
    * Completed a 6-Pillar review matrix documenting verified controls and future production enhancements (such as Aurora Global DB or Route 53 Failover for `RPO < 1 min` SLAs)

* **FinOps Teardown & Portfolio Readiness:**
  * Executed zero-waste cleanup discipline preserving Free Tier / personal budget:
    * Deleted application, CI/CD, database, and network CloudFormation stacks in reverse dependency order via `aws cloudformation delete-stack` and cleared ECR images, NAT Gateways, ALBs, and Elastic IPs
    * Audited active regional inventories (`aws ec2 describe-addresses`, `aws rds describe-db-instances`, `aws ecs list-clusters`), AWS Cost Explorer, and AWS Budgets to confirm `$0` ongoing hourly compute, NAT, or RDS charges
    * Consolidated final Capstone diagrams, CloudFormation templates, and validation logs into the internship portfolio repository

* **Key Takeaways:**
  * Synthesized 12 weeks of progressive hands-on engineering—from IAM/VPC foundations to Serverless, Containers, IaC/CI/CD, Data Analytics/AI, and Well-Architected Capstones—into an architect-level workflow
  * Internalized that production-ready AWS engineering demands simultaneous mastery of networking isolation, automated IaC repeatability, security-by-default, observability, and cost governance
  * Built a reusable portfolio of CloudFormation templates, CI/CD configs, CLI patterns, and architectural trade-off checklists ready for real-world Cloud Solutions Architect engagements
  * Concluded the 12-week FCAJ internship technical roadmap with complete, reproducible documentation across all core AWS domains
