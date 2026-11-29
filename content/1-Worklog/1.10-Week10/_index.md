---
title: "Week 10 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Replace error-prone manual ClickOps provisioning with declarative Infrastructure as Code (IaC) using modular AWS CloudFormation YAML templates.
* Master CloudFormation template anatomy, intrinsic functions, cross-stack exports, Change Sets, Drift Detection, and `DeletionPolicy` protections.
* Evaluate IaC ecosystem trade-offs comparing raw AWS CloudFormation, AWS CDK (imperative constructs), and HashiCorp Terraform.
* Design automated AWS CI/CD delivery pipelines connecting GitHub source repositories with AWS CodeBuild, CodeDeploy, and CodePipeline.
* Provision a multi-resource CloudFormation stack safely via Change Sets and build a CodePipeline automating build and deployment to S3/CloudFront or ECS on every commit.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn Infrastructure as Code principles and AWS CloudFormation template anatomy: <br>&emsp; + ClickOps manual drift risks vs. version-controlled, peer-reviewed, repeatable IaC stacks <br>&emsp; + CloudFormation sections: `AWSTemplateFormatVersion`, `Parameters`, `Mappings`, `Conditions`, `Resources`, `Outputs` <br>&emsp; + Intrinsic functions (`!Ref`, `!GetAtt`, `!Sub`, `!Join`, `!If`, `!ImportValue`) and Stack Dependencies <br> - **Practice:** <br>&emsp; + Author a CloudFormation YAML template creating a VPC (`10.2.0.0/16`), Public/Private Subnets, IGW, and Route Tables <br>&emsp; + Parameterize environment name (`dev`/`prod`) and CIDR blocks with `AllowedValues` validation <br>&emsp; + Run `aws cloudformation validate-template` and deploy the base network stack with exported VPC/Subnet IDs | 11/30/2026 | 11/30/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn CloudFormation Change Sets, Drift Detection, and stack lifecycle safety: <br>&emsp; + Previewing resource modifications and replacements safely via Change Sets before execution <br>&emsp; + Detecting out-of-band Console hotfixes via CloudFormation Drift Detection <br>&emsp; + `DeletionPolicy` (`Retain`, `Snapshot`, `Delete`) and Stack Termination Protection for stateful assets <br> - **Practice:** <br>&emsp; + Author a compute CloudFormation template importing network Outputs to deploy a Security Group and SSM-enabled EC2 instance <br>&emsp; + Modify Security Group ingress rules in YAML, create a Change Set, inspect the diff, and execute cleanly <br>&emsp; + Simulate manual Console drift on a resource tag/SG rule, run Drift Detection, and reconcile back to template state | 12/01/2026 | 12/01/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn AWS CDK vs. Terraform architectural comparison and AWS CodeBuild internals: <br>&emsp; + AWS CloudFormation (native YAML/JSON) vs. AWS CDK (TypeScript/Python L2/L3 constructs synthesizing CFN) vs. Terraform (HCL multi-cloud remote state) <br>&emsp; + AWS CodeBuild managed build environments, Docker build caching, and `buildspec.yml` phases (`install`, `pre_build`, `build`, `post_build`) <br>&emsp; + Injecting secrets securely inside `buildspec.yml` via `env.secrets-manager` and `env.parameter-store` <br> - **Practice:** <br>&emsp; + Write a `buildspec.yml` running lint/build checks, packaging static site artifacts or Docker image, and outputting build artifacts <br>&emsp; + Provision an AWS CodeBuild project with a scoped Least Privilege IAM Service Role <br>&emsp; + Trigger a standalone CodeBuild run and inspect phase-by-phase build logs in CloudWatch Logs | 12/02/2026 | 12/02/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn AWS CodeDeploy and AWS CodePipeline multi-stage orchestration: <br>&emsp; + AWS CodeDeploy deployment strategies (`In-Place` vs. `Blue/Green` ECS/EC2), `appspec.yml`, and lifecycle hooks (`BeforeAllowTraffic`, `AfterAllowTraffic`) <br>&emsp; + AWS CodePipeline stages (`Source`, `Build`, `Test`, `Manual Approval`, `Deploy`) and artifact S3 bucket encryption <br>&emsp; + GitHub OAuth integration via AWS CodeConnections (formerly CodeStar Connections) triggering webhooks on push <br> - **Practice:** <br>&emsp; + Connect a GitHub repository to AWS via CodeConnections and create a multi-stage CodePipeline (`Source` -> `Build` -> `Deploy`) <br>&emsp; + Configure CodeBuild post-build deployment syncing static build outputs to private S3 and triggering CloudFront invalidation (or updating ECS Service) <br>&emsp; + Push a code commit to `main` on GitHub and watch automated end-to-end pipeline execution | 12/03/2026 | 12/03/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn IaC/CI/CD pipeline security, rollback patterns, and clean stack teardown: <br>&emsp; + Least Privilege CI/CD runner roles, CloudFormation rollback on failure, and automated smoke tests before traffic cutover <br>&emsp; + Separating persistent stateful stacks (VPC, KMS, RDS) from ephemeral stateless application stacks <br>&emsp; + Clean stack deletion order obeying cross-stack `Export`/`!ImportValue` dependencies <br> - **Practice:** <br>&emsp; + Test an intentional build/template failure to verify CloudFormation automatic stack rollback and pipeline stage failure notification <br>&emsp; + Export pipeline execution status and CloudFormation template artifacts into documentation <br>&emsp; + Delete the CodePipeline, CodeBuild project, artifact S3 bucket, Compute stack, and Network stack in dependency order | 12/04/2026 | 12/04/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 10 Achievements:

* **Infrastructure as Code with AWS CloudFormation:**
  * Authored modular, parameterized declarative infrastructure templates:
    * Structured templates with `AWSTemplateFormatVersion`, `Parameters` (`AllowedValues` input constraints), `Mappings` (Region-to-AMI lookups), `Conditions` (`prod` vs. `dev` toggles), `Resources`, and cross-stack `Outputs`
    * Applied intrinsic functions (`!Ref`, `!GetAtt`, `!Sub`, `!Join`, `!If`, `!ImportValue`) to wire dynamic VPC, Subnet, and Security Group IDs cleanly across layered Network (`10.2.0.0/16`) and Compute stacks
    * Protected critical data resources conceptually using `DeletionPolicy: Retain` / `Snapshot`, Stack Policies against accidental replacement, and Termination Protection
  * Enforced safe change management and drift governance:
    * Validated syntax locally via `aws cloudformation validate-template` and previewed every stack mutation through `aws cloudformation create-change-set` prior to execution
    * Executed Drift Detection after simulating out-of-band Console tag/SG edits to identify and reconcile unauthorized manual changes back to Git-tracked YAML

* **IaC Ecosystem Evaluation (CloudFormation vs. CDK vs. Terraform):**
  * Compared modern IaC toolchains for team skills, abstraction reuse, and multi-cloud fit:
    * Evaluated native CloudFormation (zero external state file management, deep AWS control-plane rollback), AWS CDK (reusable L2/L3 OOP constructs in TypeScript/Python synthesizing CloudFormation), and Terraform (HCL multi-provider syntax requiring remote state storage in S3 with lockfiles)
    * Standardized layered stack decomposition separating long-lived stateful foundations (VPC/KMS/RDS) from frequently updated stateless application tiers
    * Reviewed Nested Stacks vs. Cross-Stack `Export`/`!ImportValue` patterns for scaling large modular templates

* **CI/CD Automation (CodeBuild, CodeDeploy, CodePipeline):**
  * Built automated continuous delivery pipelines from Git commit to live AWS environment:
    * Authored `buildspec.yml` workflows defining deterministic `install`, `pre_build`, `build`, and `post_build` commands with IAM-scoped secret retrieval (`env.secrets-manager` / `env.parameter-store`) and S3 build caching
    * Configured AWS CodeDeploy deployment strategies (`Blue/Green` zero-downtime traffic shifting on ECS/ALB using `appspec.yml` `BeforeAllowTraffic` / `AfterAllowTraffic` hooks vs. `In-Place` rolling updates)
    * Connected GitHub repositories securely via AWS CodeConnections to trigger multi-stage CodePipeline (`Source` -> `CodeBuild` -> `Deploy`) automatically on every push to `main`, syncing static assets to private S3 with CloudFront invalidation (or rolling ECS updates)
    * Secured CodePipeline Artifact S3 Buckets with SSE-KMS encryption and evaluated Manual Approval stages with SNS notifications before production deploys
    * Verified CloudWatch Logs build traces phase-by-phase across CodeBuild container runs

* **Deployment Safety & Teardown Hygiene:**
  * Implemented automated rollback safeguards and deterministic cleanup practices:
    * Tested CloudFormation automatic stack rollback behavior when resource creation failed validation, leaving zero half-provisioned orphaned infrastructure
    * Practiced Least Privilege CI/CD runner IAM roles scoping CodeBuild and CodePipeline strictly to target artifact buckets and deployment stacks
    * Enforced automated smoke-test validation hooks before cutting over production traffic
  * Executed clean multi-stack decommissioning discipline:
    * Deleted resources in reverse dependency order (`CodePipeline` -> `CodeBuild` -> `Artifact S3` -> `Compute Stack` -> `Network Stack`) respecting `Export`/`!ImportValue` reference locks
    * Archived verified CloudFormation YAML templates and `buildspec.yml` files into the documentation repository

* **Key Takeaways:**
  * Eliminated manual Console ClickOps configuration drift by treating both AWS infrastructure and deployment pipelines as versioned code
  * Mastered Change Sets, Drift Detection, `buildspec.yml`, and CodePipeline orchestration to deliver changes safely and repeatably
  * Understood how IaC layering and CI/CD automation form the backbone for enterprise analytics, AI integration, and production capstone deployments
  * Prepared declarative IaC templates and automated pipelines to support serverless data lakes and AI/GenAI APIs in Week 11
