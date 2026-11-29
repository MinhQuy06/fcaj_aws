---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:

* Understand containerization fundamentals, Docker image layering, and multi-stage Dockerfile optimization for minimal attack surface.
* Manage private OCI container registries using Amazon ECR with vulnerability scanning, immutable tags, and lifecycle cleanup policies.
* Architect serverless container orchestration on Amazon ECS with AWS Fargate vs. EC2 launch types and properly separated Task IAM roles.
* Execute zero-downtime rolling and Blue/Green deployments on ECS Fargate integrated with Application Load Balancer (`ip` Target Groups).
* Gain architectural clarity on Amazon EKS managed Kubernetes control planes, node provisioning modes, VPC CNI networking, and IRSA security.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn container fundamentals and production Dockerfile optimization: <br>&emsp; + Containers (cgroups/namespaces sharing host OS kernel) vs. Virtual Machines (hypervisor + full guest OS) <br>&emsp; + Multi-stage Docker builds separating build toolchains from slim/alpine runtime stages <br>&emsp; + Container security hygiene: `.dockerignore`, non-root `USER`, pinning base digests, healthcheck endpoints <br> - **Practice:** <br>&emsp; + Write a multi-stage `Dockerfile` for a lightweight Node.js/Python backend exposing `/health` and `/api/info` <br>&emsp; + Build and tag image `v1` locally (`docker build -t fcaj-api:v1 .`), verifying reduced final image size <br>&emsp; + Run the container locally with port mapping and confirm non-root process execution (`whoami`) | 11/16/2026 | 11/16/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Amazon Elastic Container Registry (ECR) lifecycle and security scanning: <br>&emsp; + Private vs. Public ECR repositories, tag immutability, and KMS image encryption <br>&emsp; + Automated scan-on-push vulnerability detection powered by Amazon Inspector <br>&emsp; + ECR Lifecycle Policies automatically expiring untagged manifests and retaining last N release tags <br> - **Practice:** <br>&emsp; + Create a private ECR repository (`fcaj-api`) with Scan on Push and tag immutability enabled <br>&emsp; + Authenticate Docker CLI using `aws ecr get-login-password` piped to `docker login` <br>&emsp; + Tag and push `fcaj-api:v1` to ECR, inspect scan findings, and attach an untagged-image expiration Lifecycle Policy | 11/17/2026 | 11/17/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Amazon ECS architecture, Fargate serverless compute, and Task IAM separation: <br>&emsp; + ECS Clusters, Task Definitions (CPU/Memory combinations, `awsvpc` ENI networking, `awslogs` driver) <br>&emsp; + Critical distinction: `Task Execution Role` (agent pulling ECR image & writing CloudWatch logs) vs. `Task Role` (app SDK permissions) <br>&emsp; + AWS Fargate (serverless per-task isolation) vs. ECS on EC2 (Cluster Capacity Providers and host tuning) <br> - **Practice:** <br>&emsp; + Create separate Least Privilege `ecsTaskExecutionRole` and `fcajAppTaskRole` IAM roles <br>&emsp; + Register ECS Task Definition (`FARGATE`, `0.25 vCPU`, `512 MB`) referencing the ECR `v1` image URI and CloudWatch Log Group <br>&emsp; + Create a CloudWatch Log Group (`/ecs/fcaj-api`) and run a standalone verification task checking container logs | 11/18/2026 | 11/18/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn ECS Services, ALB `ip` Target Group integration, and Auto Scaling: <br>&emsp; + ECS Service desired count maintenance across Multi-AZ Private Subnets <br>&emsp; + ALB Target Group `ip` target type routing directly to Fargate task ENIs via `awsvpc` <br>&emsp; + Zero-downtime Rolling Deployment parameters (`minimumHealthyPercent: 100`, `maximumPercent: 200`) vs. Blue/Green CodeDeploy <br> - **Practice:** <br>&emsp; + Provision an ALB in Public Subnets forwarding to an `ip`-mode Target Group (`/health` check) <br>&emsp; + Deploy an ECS Fargate Service (`DesiredCount=2`) in Private App Subnets with SG chaining (`sg-alb` -> `sg-ecs-task`) <br>&emsp; + Configure ECS Service Auto Scaling (Target Tracking on `ECSServiceAverageCPUUtilization` at `60%`) and verify HTTP responses | 11/19/2026 | 11/19/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn zero-downtime image rollouts and Amazon EKS architectural overview: <br>&emsp; + Performing immutable rolling updates by registering Task Definition revision `:2` and updating Service <br>&emsp; + Amazon EKS architecture: AWS-managed Multi-AZ control plane, Managed Node Groups, EKS Fargate Profiles, and EKS Auto Mode <br>&emsp; + Kubernetes networking on AWS (VPC CNI native pod IPs) and IAM Roles for Service Accounts (IRSA / EKS Pod Identity) <br> - **Practice:** <br>&emsp; + Update backend version string, build and push `fcaj-api:v2` to ECR, and register Task Definition revision `:2` <br>&emsp; + Update the ECS Service while polling the ALB URL continuously to confirm zero dropped requests during rolling swap <br>&emsp; + Scale ECS Service desired count to `0`, delete the ALB, Service, and ECR images to prevent ongoing Fargate charges | 11/20/2026 | 11/20/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 8 Achievements:

* **Containerization & Amazon ECR Engineering:**
  * Built production-ready container images with minimized size and attack surface:
    * Implemented multi-stage `Dockerfile` builds isolating build toolchains from lean runtime layers with `.dockerignore` and non-root `USER` execution
    * Compared container kernel-namespace/cgroup isolation against full-OS hypervisor virtualization across boot latency and compute density
    * Exposed lightweight `/health` probes enabling deterministic orchestrator liveness checks
  * Standardized private image registry governance in Amazon ECR:
    * Enabled Scan on Push vulnerability scanning (Amazon Inspector integration) and tag immutability to block accidental overwrites of released tags (`v1`, `v2`)
    * Authenticated Docker CLI cleanly using short-lived `aws ecr get-login-password` tokens piped to `docker login`, and verified scan findings via `aws ecr describe-image-scan-findings`
    * Configured ECR Lifecycle Policies automatically expiring untagged manifests and capping stale image retention

* **Amazon ECS & AWS Fargate Architecture:**
  * Mastered ECS control plane primitives and serverless container execution:
    * Defined Task Definitions (`0.25 vCPU`, `512 MB`, `20 GB` default ephemeral storage expandable to `200 GB`) in `awsvpc` mode giving every Fargate task its own dedicated ENI, private IP, and Security Group
    * Routed structured container `stdout`/`stderr` streams to `/ecs/fcaj-api` via the `awslogs` CloudWatch Logs driver with defined stream prefixes
    * Enforced strict IAM role separation between `Task Execution Role` (infrastructure-level ECR pull and `awslogs` CloudWatch Logs delivery) and `Task Role` (runtime AWS SDK access to DynamoDB/S3)
    * Contrasted AWS Fargate (zero EC2 patching, per-second vCPU/RAM billing, strict task isolation) with EC2 Launch Type (Cluster Capacity Providers, Reserved/Spot fleet density, and custom kernel/GPU tuning)

* **ALB Integration & Zero-Downtime Deployments:**
  * Deployed resilient, load-balanced microservice workloads across Multi-AZ Private Subnets:
    * Paired Public ALB with an `ip`-type Target Group forwarding directly to Fargate task ENIs guarded by `sg-alb` -> `sg-ecs-task` Security Group chaining
    * Configured ECS Service Auto Scaling (`Min=2`, `Max=6`) using `ECSServiceAverageCPUUtilization` Target Tracking at `60%`
    * Executed a zero-downtime rolling deployment from `fcaj-api:v1` to `fcaj-api:v2` with `minimumHealthyPercent=100` and `maximumPercent=200`, draining old tasks gracefully after new tasks passed `/health` checks
    * Evaluated Blue/Green ECS deployments orchestrated via AWS CodeDeploy with ALB test listener (`8080`) validation before production (`80`/`443`) cutover
    * Scaled Desired Count cleanly back to `0` and removed ALB, Service, and ECR test images upon completion

* **Amazon EKS Architectural Overview:**
  * Understood managed Kubernetes on AWS for multi-cloud and complex ecosystem workloads:
    * Mapped EKS components: AWS-managed Multi-AZ API Server/etcd control plane, Managed Node Groups vs. Fargate Profiles vs. EKS Auto Mode, AWS Load Balancer Controller, and VPC CNI assigning native VPC IPs to pods
    * Applied IRSA / EKS Pod Identity principles to assign granular IAM permissions at the Kubernetes ServiceAccount level rather than broad node-level Instance Profiles
    * Compared ECS (AWS-native simplicity, low operational overhead) against EKS (Kubernetes ecosystem portability, Helm/CRD richness) for architecture trade-off decisions
  * Evaluated container networking and cost governance best practices:
    * Selected Fargate Spot for fault-tolerant worker tasks and sized Task CPU/Memory accurately from CloudWatch Container Insights metrics

* **Key Takeaways:**
  * Gained end-to-end proficiency packaging microservices as immutable Docker containers, securing them in Amazon ECR, and orchestrating them serverlessly on ECS Fargate
  * Understood why separating `Task Execution Role` from `Task Role` and binding `ip` Target Groups to `awsvpc` ENIs is critical for container security
  * Verified zero-downtime rolling updates and Service Auto Scaling behind an Application Load Balancer
  * Prepared containerized and serverless workloads to integrate comprehensive observability, auditing, KMS encryption, Secrets Manager, and AWS WAF defenses in Week 9
