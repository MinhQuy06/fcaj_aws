---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Week 2 Objectives:

* Master Amazon EC2 compute architecture, instance family selection, vCPU/RAM sizing, and AWS pricing models.
* Understand the Amazon Machine Image (AMI) lifecycle, Golden AMI standardization, and automated provisioning via EC2 User Data.
* Design persistent block storage architectures using Amazon EBS volume types, Snapshots, and KMS encryption.
* Implement zero-bastion, keyless instance administration using AWS Systems Manager Session Manager, IAM Instance Profiles, and IMDSv2.
* Provision and validate Linux EC2 instances across Public and Private Subnets with attached EBS volumes and automated web services.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon EC2 architecture, instance families, and pricing models: <br>&emsp; + General Purpose (`t3`, `m6i`), Compute (`c6i`), Memory (`r6i`), and Storage (`i3`) families <br>&emsp; + Nitro System hypervisor architecture and Elastic Network Interface (ENI) attachment <br>&emsp; + On-Demand, Savings Plans, Reserved Instances, and Spot Instances trade-offs <br> - **Practice:** <br>&emsp; + Compare regional vCPU pricing and burstable CPU credit mechanics in AWS Pricing Calculator <br>&emsp; + Launch a `t3.micro` Amazon Linux 2023 instance in a Public Subnet with strict Security Group rules <br>&emsp; + Inspect instance metadata from within the host using IMDSv2 token-based curl requests | 10/05/2026 | 10/05/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn AMI lifecycle, User Data bootstrapping, and IMDSv2 hardening: <br>&emsp; + AWS Quick Start AMIs vs. AWS Marketplace vs. custom Golden AMIs <br>&emsp; + Cloud-init execution flow and EC2 User Data size/execution constraints <br>&emsp; + IMDSv1 SSRF vulnerability mitigation by enforcing IMDSv2 (`HttpTokens: required`) <br> - **Practice:** <br>&emsp; + Author a bash User Data script to patch OS packages and deploy an Nginx web server <br>&emsp; + Enforce IMDSv2 on the instance via AWS CLI `aws ec2 modify-instance-metadata-options` <br>&emsp; + Verify live HTTP rendering and inspect `/var/log/cloud-init-output.log` for bootstrap diagnostics | 10/06/2026 | 10/06/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Amazon EBS volume architectures, Snapshots, and encryption: <br>&emsp; + SSD volumes (`gp3`, `io2` Block Express) vs. HDD volumes (`st1`, `sc1`) IOPS/throughput profiles <br>&emsp; + Availability Zone affinity of EBS volumes vs. cross-AZ portability via EBS Snapshots <br>&emsp; + EBS encryption at rest using AWS KMS and Fast Snapshot Restore (FSR) concepts <br> - **Practice:** <br>&emsp; + Provision an encrypted `gp3` EBS volume (custom IOPS/throughput) in the same AZ as the EC2 instance <br>&emsp; + Attach, format with `mkfs.xfs`, mount to `/data`, and persist via UUID in `/etc/fstab` <br>&emsp; + Take an incremental EBS Snapshot and create a custom Golden AMI from the configured instance | 10/07/2026 | 10/07/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn EC2 remote access patterns and IAM Instance Profiles: <br>&emsp; + Traditional Key Pair + SSH vs. EC2 Instance Connect vs. Systems Manager (SSM) Session Manager <br>&emsp; + Elimination of inbound port 22 and bastion hosts using outbound SSM Agent control channels <br>&emsp; + IAM Instance Profiles providing temporary STS credentials without storing keys on disk <br> - **Practice:** <br>&emsp; + Create an IAM Role with `AmazonSSMManagedInstanceCore` and attach it as an Instance Profile <br>&emsp; + Launch an EC2 instance inside the Private Subnet with zero inbound Security Group rules and no public IP <br>&emsp; + Connect to the private instance interactively via SSM Session Manager from Console and AWS CLI | 10/08/2026 | 10/08/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn Elastic IP behavior, Instance lifecycle states, and Compute hygiene: <br>&emsp; + Public IPv4 ephemerality across stop/start vs. persistent Elastic IP allocation and billing <br>&emsp; + Instance states (`pending`, `running`, `stopping`, `stopped`, `terminated`) and Termination Protection <br>&emsp; + Compute Optimizer recommendations and idle instance cleanup automation <br> - **Practice:** <br>&emsp; + Allocate and associate an Elastic IP to test IP persistence across stop/start transitions <br>&emsp; + Clone a new EC2 instance from the Golden AMI into the Private Subnet and verify `/data` state <br>&emsp; + Disassociate and release unused Elastic IPs, snapshots, and lab instances to avoid idle charges | 10/09/2026 | 10/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 2 Achievements:

* **EC2 Compute Architecture & Pricing:**
  * Mastered EC2 instance family selection and Nitro System fundamentals:
    * Selected appropriate instance classes across workloads: `t3`/`m6i` (General Purpose), `c6i` (Compute Optimized), `r6i` (Memory Optimized), and `i3` (Storage Optimized)
    * Understood AWS Nitro System hardware offloading for dedicated VPC networking, EBS I/O, and hardware security
    * Analyzed T-series CPU Credit accrual/bursting mechanics and Unlimited mode overage cost implications
    * Distinguished ephemeral Instance Store NVMe volumes (data lost on stop/terminate) from persistent network-attached block storage
  * Evaluated EC2 purchasing models for workload optimization:
    * Applied On-Demand for short-term labs, Spot Instances for fault-tolerant stateless batch jobs (up to 90% savings with 2-minute interruption notice), and Compute Savings Plans for steady 1–3 year baselines
    * Verified regional hourly rate differences and Elastic IP idle billing rules (`$0.005/hour` for unattached or secondary public IPv4 addresses)

* **Amazon EBS Storage & Golden AMI Lifecycle:**
  * Engineered persistent block storage with appropriate performance tiers:
    * Contrasted `gp3` (baseline `3,000 IOPS` / `125 MB/s` independently scalable up to `16,000 IOPS`), `io2` Block Express (sub-millisecond latency up to `64,000+ IOPS`), `st1` (throughput-intensive sequential workloads), and `sc1` (cold archival HDD)
    * Understood EBS single-AZ locality vs. cross-AZ migration via incremental S3-backed Snapshots and Fast Snapshot Restore (FSR)
    * Enabled default EBS encryption at the Region level (`aws ec2 enable-ebs-encryption-by-default`) using AWS KMS
  * Executed end-to-end volume operations and image standardization:
    * Attached a secondary encrypted `gp3` volume, formatted with `mkfs.xfs`, and mounted persistently at `/data` via block UUID in `/etc/fstab` (`defaults,nofail` to prevent boot hangs)
    * Captured incremental EBS Snapshots and baked a hardened Golden AMI (`fcaj-al2023-nginx-golden`) pre-configured with Nginx via User Data

* **Zero-Bastion Secure Access & IMDSv2:**
  * Eliminated SSH attack surfaces in favor of IAM-governed session management:
    * Compared Key Pair SSH, EC2 Instance Connect (60-second ephemeral SSH key injection), and AWS Systems Manager Session Manager
    * Attached an IAM Instance Profile containing `AmazonSSMManagedInstanceCore` so SSM Agent communicates outbound over HTTPS (`443`) without inbound port `22`
    * Connected directly into Private Subnet EC2 instances using `aws ssm start-session --target <instance-id>` with session commands audited in CloudTrail
  * Hardened instance metadata access against SSRF exploits:
    * Enforced IMDSv2 (`HttpTokens: required`, `HttpPutResponseHopLimit: 1`) across all launched instances via `aws ec2 modify-instance-metadata-options`

* **Bootstrapping & EC2 Lifecycle Best Practices:**
  * Automated repeatable Linux provisioning and network identity management:
    * Authored deterministic `cloud-init` User Data scripts updating OS packages, configuring Nginx, and inspecting `/var/log/cloud-init-output.log` for diagnostics
    * Contrasted ephemeral dynamic Public IPv4 reassignment across stop/start transitions against persistent Elastic IP associations
  * Applied operational safeguards for compute reliability and FinOps hygiene:
    * Enabled Termination Protection (`--disable-api-termination`) on stateful instances and documented EC2 states (`pending`, `running`, `stopping`, `stopped`, `terminated`)
    * Audited and cleaned up unattached EBS volumes, orphaned snapshots, and unused Elastic IPs at lab completion

* **Key Takeaways:**
  * Gained practical competence sizing EC2 instances, persisting encrypted EBS storage, and automating Linux bootstrapping with User Data and Golden AMIs
  * Replaced insecure public SSH/bastion patterns with IAM Instance Profiles, IMDSv2, and AWS Systems Manager Session Manager
  * Understood why single-instance EC2 deployments inside a basic VPC require stronger cross-VPC routing and PrivateLink optimizations
  * Prepared compute workloads to integrate into enterprise Multi-AZ, Transit Gateway, and PrivateLink network architectures in Week 3
