---
title: "Week 1 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Week 1 Objectives:

* Onboard into the First Cloud AI Journey (FCAJ) program and understand the AWS Global Infrastructure and Shared Responsibility Model.
* Provision a secure AWS Free Tier account with Root MFA, dedicated IAM Admin credentials, and configured AWS CLI v2 access.
* Master AWS IAM identity and access management principles, policy evaluation logic, and Least Privilege enforcement.
* Establish proactive cloud cost governance using AWS Budgets, CloudWatch billing alarms, Cost Explorer, and Cost Allocation Tags.
* Design and deploy a foundational Custom VPC with Multi-AZ public and private subnets, Internet Gateway, NAT Gateway, and stateful/stateless traffic controls.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn FCAJ program guidelines, AWS Global Infrastructure, and Shared Responsibility Model: <br>&emsp; + Regions, Availability Zones (AZs), Local Zones, and Edge Locations <br>&emsp; + Security "of" the Cloud (AWS) vs. Security "in" the Cloud (Customer) <br>&emsp; + Core AWS service domains across Compute, Storage, Networking, and Database <br> - **Practice:** <br>&emsp; + Complete FCAJ team onboarding and set up internship documentation workspace <br>&emsp; + Inspect Region selection and service availability in AWS Management Console <br>&emsp; + Review AWS Health Dashboard and Service Quotas for target Regions | 09/28/2026 | 09/28/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn AWS account hardening and AWS CLI v2 fundamentals: <br>&emsp; + Free Tier boundaries, root user isolation, and Virtual/Hardware MFA <br>&emsp; + IAM Access Keys vs. IAM Identity Center temporary credentials <br>&emsp; + CLI profiles, output formats (json, table, text), and JMESPath `--query` filtering <br> - **Practice:** <br>&emsp; + Create AWS Free Tier account, enable Root MFA, and create an IAM Admin user <br>&emsp; + Install AWS CLI v2 and configure named profile via `aws configure` <br>&emsp; + Verify active identity and Regions using `aws sts get-caller-identity` and `aws ec2 describe-regions` | 09/29/2026 | 09/29/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn AWS IAM architecture and policy evaluation mechanics: <br>&emsp; + IAM Users, Groups, Roles, and trust relationships (AssumeRole) <br>&emsp; + AWS Managed vs. Customer Managed vs. Inline Policies <br>&emsp; + Explicit Deny vs. Allow evaluation logic and Principle of Least Privilege <br> - **Practice:** <br>&emsp; + Create separate IAM Groups (`Developers`, `ReadOnlyAuditors`) with enforced MFA condition <br>&emsp; + Author a scoped Customer Managed Policy restricting access by Region and resource tags <br>&emsp; + Test permission boundaries using IAM Policy Simulator and switch into an IAM Role | 09/30/2026 | 09/30/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn AWS Cloud Financial Management and Cost Governance: <br>&emsp; + AWS Budgets types: Cost, Usage, Reservation, and Savings Plans <br>&emsp; + CloudWatch Billing Alarms in `us-east-1` and SNS email notifications <br>&emsp; + Cost Explorer filtering and User-Defined Cost Allocation Tags <br> - **Practice:** <br>&emsp; + Enable IAM user/role access to Billing and Cost Management console <br>&emsp; + Create a Zero-Spend Budget and a Monthly Cost Budget with 50%, 80%, and 100% alerts <br>&emsp; + Configure a CloudWatch billing alarm linked to an SNS topic and activate Cost Allocation Tags | 10/01/2026 | 10/01/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn foundational Amazon VPC networking concepts: <br>&emsp; + CIDR notation, IPv4 subnet planning, and AWS reserved IPs per subnet (5 addresses) <br>&emsp; + Internet Gateway (IGW), NAT Gateway, and Route Table Longest Prefix Match <br>&emsp; + Security Groups (stateful) vs. Network ACLs (stateless) defense-in-depth <br> - **Practice:** <br>&emsp; + Create a Custom VPC (`10.0.0.0/16`) with Public (`10.0.1.0/24`) and Private (`10.0.2.0/24`) Subnets across 2 AZs <br>&emsp; + Attach an IGW, provision a NAT Gateway with Elastic IP in the Public Subnet, and configure Route Tables <br>&emsp; + Create baseline Security Groups and custom NACL rules, then inspect routing via VPC Reachability Analyzer | 10/02/2026 | 10/02/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 1 Achievements:

* **AWS Foundations:**
  * Mastered AWS Global Infrastructure design and fault isolation:
    * Understood how Regions contain at least 3 isolated Availability Zones connected via low-latency redundant fiber
    * Mapped Edge Locations and Regional Edge Caches to DNS resolution and content caching workflows
    * Evaluated service availability and compliance boundaries across Regions (e.g., `ap-southeast-1` vs. `us-east-1`)
  * Applied the AWS Shared Responsibility Model across service tiers:
    * Differentiated AWS responsibility for physical hardware, virtualization, and managed control planes
    * Identified customer responsibility for guest OS patching, IAM policies, network firewalling, and data encryption
  * Classified core AWS service categories for solution architecture:
    * Compute (EC2, Lambda, ECS), Storage (S3, EBS, EFS), Networking (VPC, Route 53, CloudFront), and Database (RDS, DynamoDB)
    * Mapped managed vs. unmanaged trade-offs based on operational overhead and scalability

* **Account & CLI Setup:**
  * Provisioned and hardened the AWS Free Tier account for daily engineering:
    * Enabled Virtual MFA on the Root account and locked away root credentials from day-to-day operations
    * Enabled IAM access to Billing Preferences and activated Free Tier usage alerts
  * Configured local terminal automation with AWS CLI v2:
    * Installed AWS CLI v2 and configured named profiles (`aws configure --profile fcaj-admin`) with `ap-southeast-1` as default Region
    * Verified credential identity, account ID, and ARN using `aws sts get-caller-identity`
    * Practiced structured CLI querying with `--output table` and `--query` JMESPath filters (`aws ec2 describe-availability-zones`)

* **IAM Security Mastery:**
  * Designed an identity hierarchy aligned with Least Privilege:
    * Organized human identities into IAM Groups (`Admins`, `Developers`, `ReadOnlyAuditors`) rather than attaching policies directly to users
    * Configured IAM Roles with explicit trust policies for temporary STS credentials instead of long-lived static keys
  * Mastered IAM Policy types and evaluation logic:
    * Compared AWS Managed Policies, Customer Managed Policies, and Inline Policies for reusability and lifecycle control
    * Authored JSON policies enforcing `aws:MultiFactorAuthPresent` and `aws:RequestedRegion` condition keys
    * Validated `Explicit Deny` > `Explicit Allow` > `Implicit Deny` behavior using IAM Policy Simulator

* **Cost Governance with AWS Budgets:**
  * Implemented multi-layer billing visibility and automated spend guardrails:
    * Compared AWS Budgets models (Cost Budgets, Usage Budgets, Reservation, and Savings Plans utilization)
    * Deployed a Monthly Cost Budget with forecasted and actual alert thresholds at `50%`, `80%`, and `100%` wired to SNS email alerts
    * Configured a CloudWatch Billing Metric Alarm in `us-east-1` (`USD` EstimatedCharges) for rapid anomaly detection
  * Standardized resource tracking for FinOps accountability:
    * Activated User-Defined Cost Allocation Tags (`Environment`, `Project`, `Owner`) in Billing Console
    * Explored Cost Explorer filters by Service, Linked Account, Tag, and Usage Type

* **VPC Networking Fundamentals:**
  * Mastered IPv4 CIDR planning and core VPC routing components:
    * Calculated usable host counts considering AWS's 5 reserved IP addresses per subnet (`.0`, `.1`, `.2`, `.3`, `.255`)
    * Distinguished Internet Gateway (1:1 NAT for public IPs) from NAT Gateway (outbound internet for private subnets)
    * Contrasted stateful Security Groups (allow-only rules, return traffic automatic) against stateless Network ACLs (ordered allow/deny rules)
  * Built a production-structured Custom VPC hands-on:
    * Created VPC `fcj-lab-vpc` (`10.0.0.0/16`) with Public Subnet (`10.0.1.0/24`, AZ-a) and Private Subnet (`10.0.2.0/24`, AZ-b)
    * Configured separate Public Route Table (`0.0.0.0/0` -> IGW) and Private Route Table (`0.0.0.0/0` -> NAT Gateway)
    * Enabled VPC Flow Logs to capture accepted and rejected network flows for baseline security auditing

* **Key Takeaways:**
  * Established a hardened AWS foundation where identity governance (IAM), cost guardrails (Budgets/Billing Alarms), and network isolation (VPC) precede workload deployment
  * Built fluency operating AWS Console and AWS CLI v2 in parallel using Least Privilege principles and repeatable tagging conventions
  * Understood how subnet routing and stateful/stateless firewall layers protect resources before launching EC2 compute workloads
  * Prepared the custom Multi-AZ VPC environment required for deploying, hardening, and managing Amazon EC2 instances in Week 2
