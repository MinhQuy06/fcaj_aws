---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Architect multi-zone Amazon S3 Data Lakes (Raw, Processed, Curated) optimized with columnar storage formats (Parquet) and Hive-style partitioning.
* Automate metadata schema discovery and serverless ETL transformations using AWS Glue Data Catalog, Crawlers, and ETL Jobs.
* Execute cost-effective interactive SQL analytics directly over S3 via Amazon Athena and evaluate BI visualization with Amazon QuickSight.
* Compare AWS pre-trained AI APIs (Rekognition, Textract, Comprehend, Translate), Generative AI on Amazon Bedrock, and custom ML on Amazon SageMaker.
* Build an S3 + Glue + Athena analytical pipeline and deploy a Serverless AI API (API Gateway + Lambda + Rekognition/Bedrock) persisting outputs to DynamoDB and S3.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn S3 Data Lake architecture and columnar storage optimization: <br>&emsp; + Multi-zone layout: `raw/` (Bronze immutable landing), `processed/` (Silver cleaned Parquet), `curated/` (Gold business aggregates) <br>&emsp; + Row-oriented CSV/JSON vs. Columnar Apache Parquet/ORC with Snappy compression <br>&emsp; + Partition pruning (`year=2026/month=11/day=25/`) reducing scan volume and query latency <br> - **Practice:** <br>&emsp; + Provision an S3 Data Lake bucket with `raw/`, `processed/`, `curated/`, and `athena-results/` prefixes <br>&emsp; + Upload sample multi-month sales/telemetry CSV and JSON datasets into partitioned `raw/` prefixes <br>&emsp; + Configure an S3 Lifecycle rule archiving `raw/` data older than 90 days to Glacier Instant Retrieval | 12/07/2026 | 12/07/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn AWS Glue Data Catalog, Crawlers, and serverless ETL concepts: <br>&emsp; + Glue Data Catalog Databases and Tables storing Hive-compatible schema metadata independently of S3 bytes <br>&emsp; + Glue Crawlers inferring schemas, partitions, and classifiers automatically across S3 prefixes <br>&emsp; + Glue ETL Jobs (PySpark `DynamicFrame`, bookmarks for incremental reads) converting raw CSV/JSON to Parquet <br> - **Practice:** <br>&emsp; + Create a Least Privilege IAM Service Role for AWS Glue restricted to the Data Lake S3 bucket <br>&emsp; + Create a Glue Database (`fcaj_analytics_db`) and run an AWS Glue Crawler over `s3://<bucket>/raw/` <br>&emsp; + Inspect generated table schemas, partition keys, and SerDe properties inside the Glue Data Catalog | 12/08/2026 | 12/08/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Amazon Athena serverless SQL querying and Amazon QuickSight BI: <br>&emsp; + Athena Trino/Presto engine pricing (`$5 per TB scanned`) and Workgroup query output/bytes-scanned limits <br>&emsp; + Optimizing Athena cost by 80–95% via `CTAS` conversion to Snappy-compressed partitioned Parquet <br>&emsp; + Amazon QuickSight SPICE in-memory caching connecting to Athena datasets for interactive dashboards <br> - **Practice:** <br>&emsp; + Configure an Athena Workgroup pointing query output to `athena-results/` with a `100 MB` per-query scan safeguard <br>&emsp; + Run aggregation queries over raw CSV data and record total data scanned (KB/MB) <br>&emsp; + Execute an Athena `CTAS` (`CREATE TABLE AS SELECT`) writing partitioned Parquet to `processed/`, re-query, and compare scan cost reduction | 12/09/2026 | 12/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn the AWS AI/ML stack: Pre-trained AI APIs, Amazon Bedrock, and Amazon SageMaker: <br>&emsp; + Managed AI APIs: Amazon Rekognition (vision), Textract (OCR/forms), Comprehend (NLP), and Translate <br>&emsp; + Generative AI with Amazon Bedrock: serverless Foundation Models, Converse API, Knowledge Bases (RAG), and Bedrock Guardrails <br>&emsp; + Custom ML overview on Amazon SageMaker (Studio notebooks, distributed training, Model Registry, real-time endpoints) <br> - **Practice:** <br>&emsp; + Compare build-vs-buy trade-offs across Rekognition/Textract APIs, Bedrock FM prompts, and SageMaker custom training <br>&emsp; + Test AWS CLI / Python SDK calls against Amazon Rekognition (`detect-labels`) or Amazon Bedrock (`converse` / `invoke-model`) <br>&emsp; + Design a Bedrock Guardrails policy filtering PII and enforcing domain topic boundaries for enterprise chat assistants | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn production Serverless AI integration patterns and analytical cost governance: <br>&emsp; + Asynchronous vs. synchronous AI inference behind API Gateway (`29s` API Gateway timeout vs. SQS/Step Functions async jobs) <br>&emsp; + Persisting structured AI inference metadata in DynamoDB and binary media artifacts in S3 <br>&emsp; + Guarding against unpartitioned Athena scans, Glue DPU over-allocation, and idle SageMaker endpoints <br> - **Practice:** <br>&emsp; + Deploy a Serverless AI endpoint (API Gateway + Lambda) calling Amazon Rekognition or Amazon Bedrock on uploaded/submitted inputs <br>&emsp; + Store structured inference results (labels/summary, confidence, timestamp) in DynamoDB and source/summary payloads in S3 <br>&emsp; + Test end-to-end via `curl`, then clean up Glue Crawlers/Tables, Athena Workgroup/S3 data, API Gateway, Lambda, and DynamoDB | 12/11/2026 | 12/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 11 Achievements:

* **Serverless Data Lake & AWS Glue Catalog:**
  * Designed a tiered Amazon S3 Data Lake separating raw ingestion from analytics-ready datasets:
    * Segmented storage prefixes into `raw/` (immutable CSV/JSON landing zone with 90-day Glacier Lifecycle rule), `processed/` (cleaned, typed Apache Parquet), `curated/` (aggregated reporting tables), and `athena-results/`
    * Organized S3 objects using Hive-style partitioning (`year=YYYY/month=MM/day=DD/`) to enable partition pruning at query time
  * Automated schema discovery and ETL design with AWS Glue:
    * Created a Glue Data Catalog database (`fcaj_analytics_db`) and ran an AWS Glue Crawler scoped with Least Privilege IAM permissions over `s3://<bucket>/raw/`
    * Inspected inferred column types, SerDe properties, and partition keys without provisioning dedicated database servers
    * Mapped PySpark `DynamicFrame` ETL jobs and Glue Job Bookmarks for incremental raw-to-Parquet batch pipelines

* **Cost-Optimized Analytics with Amazon Athena & QuickSight:**
  * Executed interactive serverless SQL over S3 while strictly controlling scan costs:
    * Configured an Athena Workgroup enforcing a per-query scan safeguard (`100 MB`) and centralized query output bucket (`athena-results/`)
    * Benchmarked raw CSV scans against a `CTAS`-generated Snappy-compressed Parquet dataset in `processed/`, verifying substantial reductions in bytes scanned (`$5/TB scanned` pricing model) via columnar projection and partition pruning
    * Compared Glue Crawler automatic partition updates vs. `MSCK REPAIR TABLE` and Partition Projection for high-cardinality time-series datasets
    * Mapped how Amazon QuickSight connects directly to Athena tables and caches snapshots in SPICE in-memory datasets for fast BI dashboards without recurring Athena scan charges

* **AWS AI Services & Generative AI on Amazon Bedrock:**
  * Evaluated the 3-tier AWS AI/ML architecture stack by use case and engineering effort:
    * **Pre-trained AI APIs:** Amazon Rekognition (`DetectLabels`/`DetectText`), Textract (structured document/table OCR), Comprehend (sentiment/entity NLP), and Translate
    * **Generative AI (Amazon Bedrock):** Serverless access to Foundation Models via unified `Converse` API, Knowledge Bases for Retrieval-Augmented Generation (RAG) chunking documents into vector indexes, and Bedrock Guardrails for PII redaction and topic filtering
    * **Custom ML (Amazon SageMaker):** End-to-end MLOps platform (Studio notebooks, distributed training, Model Registry, managed endpoints) when pre-trained or foundation models require custom weights
  * Applied build-vs-buy selection guidelines across AI/ML services:
    * Prioritized managed APIs and Bedrock Foundation Models before investing in custom SageMaker training infrastructure

* **Applied Serverless AI API Integration:**
  * Built and validated a functional AI-powered microservice hands-on:
    * Deployed API Gateway + AWS Lambda (with Least Privilege IAM permissions for Rekognition/Bedrock, DynamoDB, and S3)
    * Processed submitted input payloads, persisted structured AI responses (labels, confidence scores, model ID, or summarized text + timestamp) into DynamoDB alongside S3 artifacts
    * Distinguished synchronous API Gateway flows (capped at `29s` integration timeout) from asynchronous SQS/Step Functions inference pipelines for large documents or batch media
  * Governed analytics and AI cost hygiene:
    * Guarded against unpartitioned full-bucket Athena scans, over-provisioned Glue DPUs, and idle SageMaker endpoints
    * Enforced clean teardown of Glue Crawlers/Databases, Athena Workgroups, S3 Data Lake prefixes, Lambda, API Gateway, and DynamoDB lab tables

* **Key Takeaways:**
  * Learned how S3 + AWS Glue + Amazon Athena delivers scalable, pay-per-query Data Lake analytics without operating permanently running data warehouse clusters
  * Demonstrated empirically how columnar Apache Parquet conversion and partition pruning slash Athena query costs (`$5/TB scanned`) and boost performance
  * Mastered selecting between turnkey AI APIs, Amazon Bedrock Foundation Models/RAG/Guardrails, and custom SageMaker pipelines
  * Prepared data analytics and AI microservices alongside all core AWS building blocks to architect, deploy, audit, and present the Week 12 Well-Architected Capstone
