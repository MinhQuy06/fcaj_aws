---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Week 3 Objectives:

* Architect a production-grade Multi-AZ 3-tier VPC separating Public Web, Private Application, and Isolated Database network tiers.
* Evaluate inter-VPC and hybrid connectivity patterns using VPC Peering, AWS Transit Gateway, Site-to-Site VPN, and AWS Direct Connect.
* Eliminate NAT Gateway data-processing charges and public internet exposure for internal AWS API calls using Gateway and Interface VPC Endpoints (AWS PrivateLink).
* Apply Security Group referencing, Managed Prefix Lists, and VPC Flow Logs for granular network micro-segmentation and traffic auditing.
* Build and validate a 2-AZ 3-tier VPC with S3 Gateway Endpoint, cross-VPC Peering, and CloudWatch-backed VPC Flow Logs.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Multi-AZ 3-tier VPC subnetting and CIDR segmentation: <br>&emsp; + Dedicated subnet tiers for Web (`10.0.1.0/24`, `10.0.2.0/24`), App (`10.0.11.0/24`, `10.0.12.0/24`), and DB (`10.0.21.0/24`, `10.0.22.0/24`) <br>&emsp; + Per-AZ NAT Gateway placement for AZ-failure independence vs. single-NAT cost trade-off <br>&emsp; + Security Group chaining (referencing SG IDs) and AWS Managed Prefix Lists <br> - **Practice:** <br>&emsp; + Design IPv4 CIDR plan for a 2-AZ 3-tier VPC (`10.0.0.0/16`) reserving expansion space <br>&emsp; + Provision 6 subnets across 2 Availability Zones with dedicated Public, App, and Isolated DB Route Tables <br>&emsp; + Configure Security Group chaining so App SG accepts traffic only from Web SG and DB SG only from App SG | 10/12/2026 | 10/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn VPC Endpoints and AWS PrivateLink architecture: <br>&emsp; + Gateway Endpoints (S3, DynamoDB) operating via Route Table prefix entries at zero hourly cost <br>&emsp; + Interface Endpoints (AWS PrivateLink) projecting private ENIs and Private DNS names inside subnets <br>&emsp; + Endpoint Policies restricting access to specific S3 buckets or AWS accounts <br> - **Practice:** <br>&emsp; + Create an S3 Gateway Endpoint associated with the Private App Route Table <br>&emsp; + Launch a Private App EC2 instance without NAT Gateway access and verify `aws s3 ls` works privately <br>&emsp; + Attach a restrictive VPC Endpoint Policy permitting access only to the designated lab S3 bucket | 10/13/2026 | 10/13/2026 | <https://cloudjourney.awsstudygroup.com/> <br> <https://000058.awsstudygroup.com/1-introduce/> |
| 4 | - Learn VPC Peering vs. AWS Transit Gateway architectures: <br>&emsp; + VPC Peering point-to-point limits, non-transitive routing constraint, and non-overlapping CIDR rules <br>&emsp; + AWS Transit Gateway hub-and-spoke topology, attachments, and segmented TGW Route Tables <br>&emsp; + Cross-region peering and inter-account sharing via AWS Resource Access Manager (RAM) <br> - **Practice:** <br>&emsp; + Provision a second VPC (`10.1.0.0/16`) and establish a VPC Peering connection with `10.0.0.0/16` <br>&emsp; + Update both VPC Route Tables and Security Groups to enable cross-VPC private communication <br>&emsp; + Validate private connectivity via `ping`/`curl` across peered EC2 instances and test non-transitivity principles | 10/14/2026 | 10/14/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Hybrid Cloud Connectivity (VPN & Direct Connect) and VPC Flow Logs: <br>&emsp; + AWS Site-to-Site VPN (Virtual Private Gateway, Customer Gateway, IPsec tunnels, BGP routing) <br>&emsp; + AWS Direct Connect (dedicated fiber, VIFs: Private, Public, Transit) and MACsec/VPN failover <br>&emsp; + VPC Flow Logs capture formats (`ACCEPT`/`REJECT`), aggregation intervals, and CloudWatch/S3 destinations <br> - **Practice:** <br>&emsp; + Enable VPC Flow Logs on the 3-tier VPC streaming to a dedicated CloudWatch Log Group <br>&emsp; + Generate intentional allowed and blocked traffic between Web, App, and Peered instances <br>&emsp; + Query Flow Logs using CloudWatch Logs Insights to isolate `REJECT` entries and source/destination ports | 10/15/2026 | 10/15/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn advanced network troubleshooting and VPC security auditing: <br>&emsp; + VPC Reachability Analyzer graph evaluation for asymmetrical routing and NACL blocks <br>&emsp; + Network Access Analyzer scopes for detecting unintended internet ingress paths <br>&emsp; + Designing hub-and-spoke DNS resolution using Route 53 Resolver Inbound/Outbound Endpoints <br> - **Practice:** <br>&emsp; + Run VPC Reachability Analyzer paths from Internet Gateway to App Subnet and across VPC Peering <br>&emsp; + Intentionally misconfigure a NACL ephemeral return port rule (`1024-65535`) and diagnose the block <br>&emsp; + Clean up peering connections, extra NAT Gateways, and lab EC2 instances after archiving logs | 10/16/2026 | 10/16/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 3 Achievements:

* **Multi-AZ 3-Tier VPC Architecture:**
  * Designed fault-tolerant, tier-isolated IPv4 network topologies:
    * Segmented `10.0.0.0/16` across 2 Availability Zones into Public Web (`10.0.1.0/24`, `10.0.2.0/24`), Private App (`10.0.11.0/24`, `10.0.12.0/24`), and Isolated DB (`10.0.21.0/24`, `10.0.22.0/24`) subnets while reserving upper CIDR blocks for future tiers
    * Kept Isolated DB Route Tables completely detached from both IGW and NAT Gateway routes (`local` VPC route only)
    * Evaluated High Availability per-AZ NAT Gateways (surviving single-AZ failure) against single-NAT cost optimization for non-production labs
  * Implemented identity-driven micro-segmentation:
    * Configured Security Group referencing (`sg-web` -> `sg-app` -> `sg-db`) so policies track dynamic private IPs automatically
    * Applied AWS Managed Prefix Lists (such as `com.amazonaws.ap-southeast-1.s3`) and Customer Managed Prefix Lists to centralize CIDR sets across Security Groups and Route Tables

* **VPC Endpoints & AWS PrivateLink:**
  * Eliminated public internet traversal and NAT Gateway bandwidth fees for AWS API traffic:
    * Contrasted Gateway Endpoints (zero hourly/GB fee via Route Table prefix entries for S3 and DynamoDB) with Interface Endpoints (AWS PrivateLink ENIs billed per hour/GB for SSM, STS, KMS, ECR, and Secrets Manager)
    * Enabled VPC DNS hostnames and DNS resolution (`enableDnsHostnames`, `enableDnsSupport`) so service hostnames resolve transparently to private ENI IPs
  * Validated private S3 access and endpoint governance hands-on:
    * Deployed an S3 Gateway Endpoint (`com.amazonaws.ap-southeast-1.s3`) bound to the Private App Route Table via its managed prefix list entry
    * Verified Private App EC2 instances (with zero NAT Gateway route) accessed S3 natively over the AWS backbone via `aws s3 ls`
    * Attached a resource-scoped VPC Endpoint Policy enforcing Least Privilege access to approved S3 buckets only

* **Inter-VPC & Hybrid Connectivity:**
  * Mastered multi-VPC scaling patterns and routing constraints:
    * Analyzed VPC Peering limitations: strictly non-transitive routing (`A-B` and `B-C` does not imply `A-C`), zero overlapping CIDRs, and full-mesh route overhead (`n*(n-1)/2`)
    * Architected AWS Transit Gateway (TGW) hub-and-spoke topologies with isolated Route Domains (`Prod`, `Shared-Services`, `Inspection`) and centralized outbound NAT inspection VPCs
    * Evaluated AWS Resource Access Manager (RAM) for sharing subnets and Transit Gateway attachments across multi-account AWS Organizations
  * Built cross-VPC peering and evaluated hybrid enterprise links:
    * Connected `10.0.0.0/16` and `10.1.0.0/16` via VPC Peering, updated symmetric Route Tables, and verified private routing
    * Mapped Site-to-Site VPN (CGW, VGW/TGW, redundant dual IPsec tunnels, BGP ASN) and AWS Direct Connect (dedicated `1Gbps–100Gbps` circuits, Private/Public/Transit VIFs, VPN backup failover)

* **Network Observability & Diagnostics:**
  * Operationalized traffic visibility and automated path verification:
    * Streamed VPC Flow Logs (`version`, `srcaddr`, `dstaddr`, `dstport`, `protocol`, `action`) at 1-minute aggregation to CloudWatch Logs
    * Executed CloudWatch Logs Insights queries filtering `REJECT` traffic to pinpoint Security Group vs. NACL drops
    * Diagnosed ephemeral return-port (`1024–65535`) asymmetric blocks on stateless NACLs using VPC Reachability Analyzer and reviewed Network Access Analyzer internet-exposure scopes

* **Key Takeaways:**
  * Transitioned from single-subnet basic networking to enterprise Multi-AZ 3-tier isolation, PrivateLink cost optimization, and multi-VPC topology design
  * Gained practical ability to audit network paths, prevent unintended internet exposure, and eliminate unnecessary NAT Gateway data transfer charges
  * Understood how Transit Gateway, VPN, and Direct Connect scale hybrid architectures across multiple accounts and on-premises data centers
  * Prepared private subnet infrastructure and S3 endpoint foundations for object storage, shared file systems, CloudFront OAC, and Route 53 in Week 4
