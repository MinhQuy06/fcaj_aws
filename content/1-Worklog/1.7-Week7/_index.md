---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:

* Master AWS Lambda execution internals, memory-to-vCPU scaling, concurrency controls, cold start mitigation, and invocation patterns.
* Design serverless HTTP interfaces with Amazon API Gateway comparing REST API vs. HTTP API, authorization, throttling, and CORS.
* Architect decoupled event-driven messaging and workflow orchestration using Amazon SQS, Amazon SNS, Amazon EventBridge, and AWS Step Functions.
* Implement resilient asynchronous error handling using Dead-Letter Queues (DLQ), Lambda Destinations, visibility timeouts, and idempotency keys.
* Build a Serverless CRUD REST API (API Gateway + Lambda + DynamoDB), an S3 upload event processor, and a decoupled SQS + Lambda + DLQ + SNS alerting pipeline.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn AWS Lambda internals, execution lifecycle, and scaling controls: <br>&emsp; + Memory allocation (`128 MB` to `10,240 MB`) proportionally scaling vCPU (`1,769 MB` = 1 full vCPU) and `900s` max timeout <br>&emsp; + Execution Roles (Least Privilege), Environment Variables, Lambda Layers, and Cold Start optimization <br>&emsp; + Unreserved vs. Reserved Concurrency (throttling protection) vs. Provisioned Concurrency <br> - **Practice:** <br>&emsp; + Author Python/Node.js Lambda functions with scoped IAM Execution Roles for DynamoDB and CloudWatch Logs <br>&emsp; + Package shared utility libraries into a Lambda Layer and attach it across functions <br>&emsp; + Invoke functions synchronously via `aws lambda invoke` and benchmark execution duration across `128 MB` vs. `512 MB` | 11/09/2026 | 11/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn Amazon API Gateway architecture and Serverless REST API design: <br>&emsp; + HTTP API (low latency, lower cost, JWT/IAM auth) vs. REST API (API Keys, Usage Plans, caching, WAF, request transformation) <br>&emsp; + Lambda Proxy Integration (`event.requestContext`, path/query parameters, structured JSON responses) <br>&emsp; + Stage deployments, Throttling (Rate & Burst limits), CORS preflight, and Cognito/Lambda Authorizers <br> - **Practice:** <br>&emsp; + Build a Serverless CRUD REST API (`POST /items`, `GET /items/{id}`, `DELETE /items/{id}`) backed by Lambda and DynamoDB <br>&emsp; + Enable CORS headers and configure stage throttling limits (`rateLimit: 50`, `burstLimit: 100`) <br>&emsp; + Test all CRUD endpoints end-to-end via `curl` and verify DynamoDB item persistence and CloudWatch logs | 11/10/2026 | 11/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn S3 Event Notifications and asynchronous Lambda invocation models: <br>&emsp; + Synchronous (API Gateway) vs. Asynchronous (S3, SNS — internal queue + 2 automatic retries) vs. Event Source Mapping (SQS, DynamoDB Streams) <br>&emsp; + S3 Event Notifications (`s3:ObjectCreated:*`) prefix/suffix filtering and resource-based permission policies <br>&emsp; + Handling async failures with Lambda On-Failure Destinations vs. Dead-Letter Queues <br> - **Practice:** <br>&emsp; + Configure S3 Event Notifications filtered on prefix `uploads/` to trigger an image/file metadata processor Lambda <br>&emsp; + Parse S3 event payloads in Lambda to record object metadata (key, size, ETag, timestamp) into DynamoDB <br>&emsp; + Upload test files via AWS CLI and verify near-instant metadata indexing in DynamoDB | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn Amazon SQS & SNS decoupled messaging and backpressure resilience: <br>&emsp; + SQS Standard (high throughput, at-least-once, best-effort ordering) vs. FIFO (`MessageGroupId`, `MessageDeduplicationId`, exactly-once processing) <br>&emsp; + SQS Visibility Timeout (set >= 6x Lambda timeout), Long Polling (`WaitTimeSeconds: 20`), and DLQ Redrive Policy (`maxReceiveCount: 3`) <br>&emsp; + SNS Pub/Sub Fan-out pattern delivering one event to multiple SQS queues and email/HTTPS subscribers <br> - **Practice:** <br>&emsp; + Create a primary SQS queue paired with an SQS Dead-Letter Queue (`maxReceiveCount: 3`) and an SNS Alert Topic <br>&emsp; + Wire a worker Lambda via SQS Event Source Mapping (`BatchSize: 5`, `ReportBatchItemFailures`) <br>&emsp; + Inject malformed poison messages, observe 3 retries moving payloads to the DLQ, and trigger a CloudWatch DLQ-depth alarm to SNS | 11/12/2026 | 11/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn Amazon EventBridge and AWS Step Functions workflow orchestration: <br>&emsp; + EventBridge Default/Custom Event Buses, JSON event pattern matching, SaaS integration, and Archive/Replay <br>&emsp; + AWS Step Functions Standard (long-running auditability, up to 1 year) vs. Express (high-volume short workflows) <br>&emsp; + Coordinating multi-step sagas with `Task`, `Choice`, `Parallel`, `Retry`, and `Catch` states in Amazon States Language (ASL) <br> - **Practice:** <br>&emsp; + Create an EventBridge Rule matching custom application events (`OrderPlaced`) routing simultaneously to SQS and CloudWatch Logs <br>&emsp; + Draft an ASL Step Functions state machine orchestrating order validation, payment retry, and failure compensation <br>&emsp; + Delete lab API Gateway stages, Lambda functions, SQS queues, and DynamoDB tables after archiving execution traces | 11/13/2026 | 11/13/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 7 Achievements:

* **AWS Lambda Compute & Concurrency Engineering:**
  * Mastered Lambda execution model, performance tuning, and operational guardrails:
    * Sized memory allocations (`128 MB`–`10,240 MB`) knowing CPU, network bandwidth, and `/tmp` ephemeral storage scale proportionally (`1,769 MB` = 1 full vCPU), and tuned timeout limits below `900s`
    * Isolated shared dependencies into reusable Lambda Layers and attached Least Privilege IAM Execution Roles scoped strictly to target DynamoDB tables and CloudWatch Log Groups
    * Contrasted Unreserved Concurrency, Reserved Concurrency (capping burst impact on downstream RDS/APIs), and Provisioned Concurrency (eliminating cold starts for latency-sensitive endpoints)
  * Applied three distinct AWS Lambda invocation patterns:
    * Executed Synchronous invocation (API Gateway), Asynchronous invocation (S3 notifications with internal queue + 2 automatic retries + On-Failure Destinations), and Event Source Mapping polling (SQS with partial batch failure reporting)
    * Benchmarked execution latency improvements across `128 MB` vs. `512 MB` memory configurations via `aws lambda invoke`

* **Serverless APIs with Amazon API Gateway:**
  * Designed and deployed production-aligned REST endpoints without managing servers:
    * Compared API Gateway HTTP API (up to 70% lower cost and minimal latency for JWT/IAM + Lambda) with REST API (API Keys, Usage Plans, response caching, WAF attachment, and request/response transformation)
    * Built a Serverless CRUD API (`POST`, `GET`, `DELETE` on `/items`) using Lambda Proxy Integration backed by DynamoDB
    * Configured stage throttling (`rateLimit: 50`, `burstLimit: 100`), CORS preflight headers, Cognito/Lambda Authorizer concepts, and structured HTTP status codes (`200`, `201`, `400`, `404`, `500`)

* **Event-Driven Messaging & Fan-Out (SQS, SNS, EventBridge):**
  * Engineered decoupled asynchronous pipelines resilient to downstream spikes and poison messages:
    * Differentiated SQS Standard (unlimited throughput, at-least-once delivery) from SQS FIFO (strict ordering via `MessageGroupId` and 5-minute `MessageDeduplicationId` deduplication)
    * Enabled SQS Long Polling (`WaitTimeSeconds=20`) to minimize empty receives, set Visibility Timeout >= 6x Lambda timeout, and enabled `ReportBatchItemFailures` to avoid reprocessing successful batch items
    * Built an automated S3 `uploads/` Event Notification pipeline indexing object metadata to DynamoDB and an SQS + Lambda + DLQ (`maxReceiveCount=3`) + CloudWatch Alarm + SNS email alerting pipeline
  * Designed centralized event routing via Amazon EventBridge:
    * Configured content-based EventBridge Rules filtering JSON attributes across decoupled consumers without tight producer-consumer coupling, and reviewed Archive/Replay capabilities

* **Async Resilience & Error Isolation Patterns:**
  * Built poison-message isolation and deterministic partial-batch retry controls:
    * Set SQS `VisibilityTimeout` >= 6x Lambda function timeout plus batch processing window to prevent duplicate concurrent execution
    * Enabled `ReportBatchItemFailures` (`BatchSize=5`) so a single invalid message returns only its `itemIdentifier` while committed records remain deleted from SQS
    * Wired SQS Dead-Letter Queues (`maxReceiveCount=3`) to CloudWatch `ApproximateNumberOfMessagesVisible` alarms and SNS email notifications
    * Enforced consumer idempotency via DynamoDB `ConditionExpression` (`attribute_not_exists(eventId)`) to absorb at-least-once delivery duplicates safely

* **Workflow Orchestration with AWS Step Functions:**
  * Structured stateful distributed workflows cleanly outside monolithic Lambda code:
    * Contrasted Standard Workflows (exactly-once auditable execution history up to 1 year) with Express Workflows (at-least-once high-throughput event processing up to 5 minutes)
    * Designed Amazon States Language (ASL) definitions leveraging `Task`, `Choice`, `Parallel`, exponential backoff `Retry` policies, and `Catch` fallback transitions for saga compensation

* **Key Takeaways:**
  * Transitioned from continuously running EC2 servers to pay-per-invocation, event-driven Serverless architectures with automatic scaling and built-in retry resilience
  * Learned how SQS buffering, Dead-Letter Queues, and EventBridge decoupling protect backend systems from traffic bursts and partial downstream failures
  * Recognized Lambda execution constraints (15-minute ceiling, package limits, cold starts) where containerized microservices offer superior portability and control
  * Prepared serverless APIs and backend service experience to containerize and orchestrate workloads on Docker, ECR, ECS Fargate, and EKS in Week 8
