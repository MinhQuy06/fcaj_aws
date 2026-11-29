---
title: "Week 4 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Week 4 Objectives:

* Master Amazon S3 internal storage classes, lifecycle automation, versioning, replication, access controls, and encryption options.
* Compare AWS storage services (EBS, EFS, FSx, S3) and centralize cross-service backup governance with AWS Backup.
* Architect secure global static content delivery using Amazon CloudFront with Origin Access Control (OAC) and cache optimization.
* Understand Amazon Route 53 DNS architecture, Alias records, health checks, and traffic routing policies.
* Deploy a private S3 static web application fronted by CloudFront OAC, generate Pre-signed URLs via AWS CLI, and mount a shared Amazon EFS across Multi-AZ EC2 instances.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Amazon S3 storage classes, durability, and lifecycle management: <br>&emsp; + 11 nines (`99.999999999%`) durability across Standard, Standard-IA, One Zone-IA, and Intelligent-Tiering <br>&emsp; + Glacier Instant Retrieval, Glacier Flexible Retrieval, and Glacier Deep Archive retrieval SLAs <br>&emsp; + S3 Versioning, Lifecycle Transition/Expiration rules, and CRR/SRR Replication prerequisites <br> - **Practice:** <br>&emsp; + Create a versioned S3 bucket with Block Public Access enabled and default SSE-S3 encryption <br>&emsp; + Configure an S3 Lifecycle rule transitioning objects to Standard-IA at 30 days and Glacier at 90 days <br>&emsp; + Upload multiple object versions and test noncurrent version expiration and delete-marker recovery | 10/19/2026 | 10/19/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Amazon S3 security, encryption modes, and temporary access patterns: <br>&emsp; + Bucket Policies vs. IAM Policies vs. legacy ACLs (Bucket Owner Enforced best practice) <br>&emsp; + Server-Side Encryption: SSE-S3 (AES-256) vs. SSE-KMS (audit trail & key rotation) vs. DSSE-KMS <br>&emsp; + Time-bound delegated object sharing with S3 Pre-signed URLs and VPC Gateway Endpoint alignment <br> - **Practice:** <br>&emsp; + Author a Bucket Policy enforcing HTTPS-only (`aws:SecureTransport: false` Deny) and SSE-KMS headers <br>&emsp; + Generate a time-limited Pre-signed URL via `aws s3 presign --expires-in 300` and verify browser access <br>&emsp; + Confirm direct unauthenticated object URLs return `403 AccessDenied` while Pre-signed URLs succeed | 10/20/2026 | 10/20/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn shared file systems (EFS, FSx) and storage selection trade-offs: <br>&emsp; + Selection matrix across EBS (single-AZ block), EFS (elastic Multi-AZ NFSv4), FSx (Windows/Lustre/ONTAP/OpenZFS), and S3 (object) <br>&emsp; + EFS Performance Modes (General Purpose vs. Max I/O) and Throughput Modes (Elastic, Bursting, Provisioned) <br>&emsp; + AWS Backup centralized backup plans, immutable Vault Lock, and cross-region copy policies <br> - **Practice:** <br>&emsp; + Provision an encrypted Amazon EFS file system with Mount Targets in 2 Private Subnets across different AZs <br>&emsp; + Configure EFS Security Group allowing inbound NFS (`2049`) exclusively from the App EC2 Security Group <br>&emsp; + Mount the EFS across 2 EC2 instances in separate AZs with TLS in transit (`mount -t efs -o tls`) and verify concurrent writes | 10/21/2026 | 10/21/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Amazon CloudFront global content delivery and Origin Access Control: <br>&emsp; + Edge Locations, Regional Edge Caches, Cache Hit Ratio, and TTL cache policies <br>&emsp; + Securing private S3 origins with Origin Access Control (OAC) over deprecated OAI <br>&emsp; + Cache invalidation workflows vs. versioned asset filenames (`app.v2.js`) for zero-cost cache busting <br> - **Practice:** <br>&emsp; + Upload a static web build (`index.html`, CSS, JS) to a completely private S3 bucket <br>&emsp; + Create a CloudFront Distribution with OAC enabled, HTTPS redirect (`redirect-to-https`), and Managed CachingOptimized policy <br>&emsp; + Update the S3 Bucket Policy for the CloudFront distribution ARN, verify global HTTPS delivery, and test invalidation | 10/22/2026 | 10/22/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn Amazon Route 53 DNS architecture and traffic routing policies: <br>&emsp; + Public Hosted Zones vs. Private Hosted Zones (split-horizon VPC DNS) <br>&emsp; + Route 53 Alias records (apex domain support, zero query cost to AWS targets) vs. standard CNAME <br>&emsp; + Routing Policies: Simple, Weighted, Latency, Failover (Active-Passive), Geolocation, and Multi-Value Answer <br> - **Practice:** <br>&emsp; + Inspect DNS record resolution workflows and evaluate Alias routing for CloudFront and ALB targets <br>&emsp; + Design an Active-Passive Failover routing policy with Route 53 Health Checks and backup S3 static site <br>&emsp; + Clean up EFS Mount Targets, CloudFront Distribution, and lab S3 bucket versions after capturing architecture notes | 10/23/2026 | 10/23/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 4 Achievements:

* **Amazon S3 Architecture & Security:**
  * Mastered S3 storage tiering and automated data lifecycle engineering:
    * Classified all 7 S3 storage classes based on access frequency, minimum storage duration (`30`, `90`, and `180` days), and retrieval latency (milliseconds to `12` hours)
    * Enabled S3 Versioning and automated Lifecycle Policies transitioning cold objects from Standard to Standard-IA (30 days) and Glacier Flexible Retrieval (90 days), plus purging noncurrent versions
    * Evaluated Cross-Region Replication (CRR) and Same-Region Replication (SRR) prerequisites (Versioning enabled on both source and destination buckets)
    * Relied on S3 Strong Read-After-Write consistency for immediate `PUT`/`DELETE` visibility across workflows
  * Enforced defense-in-depth S3 security controls:
    * Kept S3 Block Public Access enabled globally (`BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy`, `RestrictPublicBuckets`) with Bucket Owner Enforced ACL deactivation
    * Authored Bucket Policies rejecting non-TLS (`aws:SecureTransport: false`) requests and contrasting SSE-S3, SSE-KMS (CloudTrail audit trail), and DSSE-KMS
    * Generated temporary 5-minute Pre-signed URLs via `aws s3 presign s3://<bucket>/<key> --expires-in 300` while verifying raw object URLs return `403 AccessDenied`

* **AWS Storage Matrix & Shared File Systems (EBS, EFS, FSx):**
  * Formulated an architectural storage decision matrix across AWS workloads:
    * Mapped EBS for single-AZ low-latency block volumes, EFS for Multi-AZ Linux POSIX NFSv4 sharing, FSx (`Windows File Server`, `Lustre`, `NetApp ONTAP`, `OpenZFS`) for specialized enterprise/HPC file protocols, and S3 for unlimited object storage
    * Evaluated EFS Performance Modes (`General Purpose` vs. `Max I/O`) and Throughput Modes (`Elastic`, `Bursting`, `Provisioned`)
  * Deployed and validated Multi-AZ Amazon EFS hands-on:
    * Created an encrypted EFS file system with Elastic Throughput mode and Mount Targets across 2 Private Subnets (`port 2049` restricted to `sg-app`)
    * Mounted the shared volume over TLS (`mount -t efs -o tls`) simultaneously across two EC2 instances in AZ-a and AZ-b and verified immediate cross-AZ file synchronization

* **Global Content Delivery with CloudFront & OAC:**
  * Architected edge-cached static delivery without exposing S3 publicly:
    * Configured a CloudFront Distribution serving private S3 assets through Origin Access Control (OAC) signed with SigV4 via `cloudfront.amazonaws.com` service principal
    * Applied `Redirect HTTP to HTTPS`, HTTP/2 + HTTP/3 support, and CloudFront Managed `CachingOptimized` Cache Policy to maximize Edge Cache Hit Ratio
    * Executed selective path invalidations (`/index.html`) and evaluated filename hashing (`bundle.<hash>.js`) to eliminate recurring invalidation fees

* **DNS Engineering & Centralized Backup (Route 53 & AWS Backup):**
  * Designed DNS resolution and global resilience routing patterns in Route 53:
    * Distinguished Public Hosted Zones from Private Hosted Zones bound to internal VPCs (`enableDnsHostnames` + `enableDnsSupport`)
    * Applied Route 53 Alias records at zone apex (`example.com`) pointing directly to CloudFront Distributions and ALBs at zero AWS Alias query cost
    * Evaluated routing policies across use cases: Simple, Weighted (canary releases), Latency (lowest RTT region), Failover (Active-Passive DR with HTTP Health Checks), Geolocation (compliance localization), and Multi-Value Answer
  * Standardized cross-service backup governance with AWS Backup:
    * Defined AWS Backup Plans with automated cron schedules, retention lifecycles, cross-region copy rules, and immutable Vault Lock WORM protection

* **Key Takeaways:**
  * Learned how to build cost-optimized, globally distributed, and strictly private storage pipelines using S3, EFS, CloudFront OAC, and Route 53
  * Eliminated public S3 bucket exposures completely through Block Public Access, HTTPS-only Bucket Policies, Pre-signed URLs, and CloudFront OAC
  * Understood how Multi-AZ EFS bridges shared state gaps when transitioning from single EC2 instances to horizontally scaled instance fleets
  * Prepared static edge delivery and shared storage foundations to integrate behind Elastic Load Balancing and Auto Scaling Groups in Week 5
