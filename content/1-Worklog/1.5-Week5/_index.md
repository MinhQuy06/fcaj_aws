---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Week 5 Objectives:

* Compare Elastic Load Balancing offerings (ALB, NLB, GWLB) across OSI layers, routing capabilities, latency, and IP preservation.
* Configure Application Load Balancer (ALB) listeners, path/host-based routing rules, Target Groups, health checks, and deregistration delays.
* Standardize stateless compute deployments using versioned EC2 Launch Templates and User Data bootstrapping.
* Architect self-healing, elastically scalable compute tiers with EC2 Auto Scaling Groups (ASG) using Target Tracking, Step, and Scheduled scaling policies.
* Deploy an ALB in Public Subnets routing to a Multi-AZ Private Auto Scaling Group and validate Scale-Out, Auto Healing, and Scale-In under synthetic CPU load.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Elastic Load Balancing (ELB) architecture and load balancer types: <br>&emsp; + Application Load Balancer (Layer 7 HTTP/HTTPS/gRPC, path/host routing, WAF integration) <br>&emsp; + Network Load Balancer (Layer 4 TCP/UDP/TLS, ultra-low latency, static IPs, source IP preservation) <br>&emsp; + Gateway Load Balancer (Layer 3/4 GENEVE inline virtual firewall/IDS inspection appliances) <br> - **Practice:** <br>&emsp; + Design an architecture diagram placing an internet-facing ALB across 2 Public Subnets (`10.0.1.0/24`, `10.0.2.0/24`) <br>&emsp; + Configure Security Group chaining: `sg-alb` (`80`/`443` from `0.0.0.0/0`) -> `sg-app` (app port from `sg-alb` only) <br>&emsp; + Create a Target Group (`instance` target type) with `/health` HTTP `200` check intervals and thresholds | 10/26/2026 | 10/26/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn ALB advanced traffic routing, Cross-Zone balancing, and session affinity: <br>&emsp; + Listener rules evaluation order: host-based (`api.domain`), path-based (`/api/*`), header/query matching <br>&emsp; + Cross-Zone Load Balancing traffic distribution behavior across ALB vs. NLB <br>&emsp; + Sticky Sessions (duration-based `AWSALB` vs. application cookies) and Deregistration Delay <br> - **Practice:** <br>&emsp; + Provision an internet-facing ALB with HTTP Listener (`80`) and dual path-based rules (`/v1/*` and default) <br>&emsp; + Tune Target Group Health Check parameters (Interval `15s`, Healthy `2`, Unhealthy `2`, Deregistration Delay `30s`) <br>&emsp; + Inspect `X-Forwarded-For` and `X-Forwarded-Proto` headers on backend targets | 10/27/2026 | 10/27/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn EC2 Launch Templates and Auto Scaling Group (ASG) fundamentals: <br>&emsp; + Launch Templates versioning, IMDSv2 enforcement, IAM Instance Profiles, and encrypted EBS defaults <br>&emsp; + ASG capacity boundaries (`Min`, `Desired`, `Max`), AZ rebalancing, and Termination Policies <br>&emsp; + Health Check Types (`EC2` status checks vs. `ELB` application health checks) and Grace Period tuning <br> - **Practice:** <br>&emsp; + Create a versioned Launch Template (`v1`) with Amazon Linux 2023, Nginx + `stress-ng` installed via User Data <br>&emsp; + Deploy an ASG across 2 Private App Subnets (`Min=2, Desired=2, Max=4`) attached to the ALB Target Group <br>&emsp; + Switch ASG Health Check Type to `ELB` with a `120s` Grace Period and verify ALB traffic spreads across both AZs | 10/28/2026 | 10/28/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Auto Scaling policies, Warm Pools, and instance lifecycle hooks: <br>&emsp; + Dynamic scaling: Target Tracking vs. Step Scaling vs. Simple Scaling cooldown periods <br>&emsp; + Scheduled Scaling for predictable business traffic peaks and Predictive Scaling via ML forecasting <br>&emsp; + ASG Warm Pools for fast initialization of heavyweight applications and Instance Refresh rolling updates <br> - **Practice:** <br>&emsp; + Attach a Target Tracking Scaling Policy maintaining Average CPU Utilization at `50%` across the ASG <br>&emsp; + Connect to an ASG instance via SSM Session Manager and run `stress-ng --cpu 2 --timeout 300s` <br>&emsp; + Monitor CloudWatch Alarm state transitions, ASG Scale-Out launch to 3–4 instances, and Scale-In after load drops | 10/29/2026 | 10/29/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn Auto Healing validation, zero-downtime updates, and stateless architecture hygiene: <br>&emsp; + Distinguishing EC2 hardware failure recovery from application-level HTTP `5xx` ELB failure replacement <br>&emsp; + Rolling out AMI/User Data changes via Launch Template `v2` + ASG Instance Refresh (`MinHealthyPercentage: 50`) <br>&emsp; + Stateless compute best practices (externalizing sessions/files to ElastiCache/EFS/S3) <br> - **Practice:** <br>&emsp; + Manually stop Nginx or terminate one running EC2 instance in the ASG and measure Auto Healing replacement time <br>&emsp; + Publish Launch Template `v2` and trigger an ASG Instance Refresh verifying zero HTTP downtime via continuous curl polling <br>&emsp; + Scale ASG down to `0` and remove the ALB and Launch Template resources after testing | 10/30/2026 | 10/30/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 5 Achievements:

* **Elastic Load Balancing (ELB) Architecture:**
  * Selected and configured appropriate load balancers across OSI network layers:
    * Contrasted Application Load Balancer (Layer 7 HTTP/HTTPS/gRPC, path/host routing, `X-Forwarded-For` header injection, WAF integration), Network Load Balancer (Layer 4 TCP/UDP/TLS, static per-AZ IPv4/Elastic IPs, source IP preservation), and Gateway Load Balancer (Layer 3/4 GENEVE virtual firewall inspection)
    * Enabled Cross-Zone Load Balancing on ALB (default-on with zero cross-AZ data charge) vs. opt-in cross-AZ data rules on NLB
    * Evaluated Sticky Sessions (`AWSALB` duration-based vs. application-generated cookies) against stateless horizontal routing
  * Hardened ingress and target group health verification:
    * Implemented strict Security Group chaining (`0.0.0.0/0` -> `sg-alb:80/443` -> `sg-app:80`), leaving Private App EC2 instances completely unreachable directly from the internet
    * Configured Target Group health checks (`HTTP /health`, Interval `15s`, Timeout `5s`, Healthy/Unhealthy threshold `2`, Deregistration Delay `30s`) for rapid failure detection and graceful connection draining
    * Configured ALB Listener rules evaluating host headers, path prefixes (`/v1/*`), and HTTP-to-HTTPS `301` redirect actions

* **Launch Templates & Stateless Compute:**
  * Standardized immutable-style server provisioning with EC2 Launch Templates:
    * Created versioned Launch Templates (`v1`, `v2`) encapsulating Golden AMI ID, `t3.micro` sizing, `sg-app`, `AmazonSSMManagedInstanceCore` Instance Profile, IMDSv2 (`HttpTokens: required`), and encrypted `gp3` root volumes
    * Embedded deterministic `cloud-init` User Data installing Nginx, exposing instance AZ/ID health endpoints, and pre-installing `stress-ng` for capacity benchmarking
    * Replaced deprecated Launch Configurations with Launch Templates to support mixed-instance policies and version tracking
  * Practiced zero-downtime fleet upgrades:
    * Rolled out Launch Template `v2` using ASG Instance Refresh with `MinHealthyPercentage=50`, verifying uninterrupted HTTP `200` responses during rolling replacement

* **Auto Scaling Groups & Dynamic Scaling Policies:**
  * Built elastic Multi-AZ capacity management with self-healing guarantees:
    * Configured ASG across 2 Private App Subnets (`10.0.11.0/24`, `10.0.12.0/24`) with `Min=2`, `Desired=2`, `Max=4` to survive complete single-AZ outages
    * Selected `ELB` Health Check Type with a `120s` Health Check Grace Period so ASG replaces instances whose web server crashes even if the underlying EC2 hypervisor remains healthy
    * Compared Target Tracking (thermostat-style metric targeting), Step Scaling (alarm threshold tiers), Scheduled Scaling (predictable peaks), Predictive Scaling (ML forecasting), and Warm Pools (pre-initialized stopped instances)
  * Executed empirical load testing and failure injection:
    * Triggered Scale-Out under synthetic CPU stress (`stress-ng --cpu 2 --timeout 300s`) crossing the `50%` Target Tracking CPU alarm threshold
    * Observed automatic Scale-In after the default `300s` stabilization period once CPU utilization dropped, and verified Auto Healing replacement after terminating a healthy node

* **High Availability Best Practices:**
  * Enforced architectural rules required for horizontal elasticity:
    * Verified stateless compute principles: storing session state in external stores (DynamoDB/ElastiCache) and uploaded assets in S3/EFS rather than local EBS disk
    * Tuned Health Check Grace Period above application boot duration (`cloud-init` completion time) to prevent premature instance termination loops
    * Configured ASG Termination Policies (`OldestLaunchTemplate` / `Default` AZ balance) to keep Multi-AZ distribution balanced during Scale-In
  * Enforced clean lab decommissioning discipline:
    * Scaled ASG capacity down to `0` and deleted the ALB, Target Group, and Launch Template versions cleanly after testing

* **Key Takeaways:**
  * Transitioned from fragile single-instance compute to self-healing, Multi-AZ horizontally scalable architectures fronted by Elastic Load Balancing
  * Validated firsthand how ALB Security Group chaining, ELB health checks, and Target Tracking ASG policies respond to traffic spikes and node failures automatically
  * Recognized that horizontally scaled stateless EC2 fleets require centralized, Multi-AZ managed databases rather than local database processes on instances
  * Prepared the Multi-AZ Application tier to connect securely to isolated relational, NoSQL, and in-memory databases in Week 6
