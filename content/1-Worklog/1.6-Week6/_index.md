---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Apply purpose-built database selection criteria across relational (RDS/Aurora), NoSQL key-value/document (DynamoDB), and in-memory caching (ElastiCache) workloads.
* Understand Amazon RDS High Availability (Multi-AZ synchronous standby) vs. Read Replicas (asynchronous read scaling), backups, and Point-in-Time Recovery (PITR).
* Master Amazon Aurora distributed storage architecture, Aurora Serverless v2, and Global Databases.
* Design Amazon DynamoDB single-table schemas with Partition Keys, Sort Keys, LSI/GSI indexes, capacity modes, Streams, TTL, and DAX.
* Deploy an isolated Multi-AZ RDS instance and a DynamoDB table with Global Secondary Index, verifying secure App-tier connectivity, backups, and CLI CRUD operations.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Learn purpose-built AWS database taxonomy and Amazon RDS fundamentals: <br>&emsp; + Relational ACID guarantees vs. NoSQL horizontal scale vs. sub-millisecond In-Memory caching <br>&emsp; + RDS engines (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server) and DB Subnet Groups <br>&emsp; + Multi-AZ synchronous standby (automatic DNS failover) vs. Read Replicas (asynchronous scaling) <br> - **Practice:** <br>&emsp; + Create an RDS DB Subnet Group spanning the 2 Isolated DB Subnets (`10.0.21.0/24`, `10.0.22.0/24`) <br>&emsp; + Configure `sg-db` allowing port `5432`/`3306` exclusively from `sg-app` with zero public accessibility (`--no-publicly-accessible`) <br>&emsp; + Deploy a PostgreSQL/MySQL RDS instance encrypted with KMS and inspect automated backup retention settings | 11/02/2026 | 11/02/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Learn RDS operational resilience, Parameter Groups, and Amazon Aurora architecture: <br>&emsp; + Automated Backups (1–35 days) + Point-in-Time Recovery (PITR) to any second vs. Manual Snapshots <br>&emsp; + Custom DB Parameter Groups, RDS Proxy connection pooling, and IAM Database Authentication <br>&emsp; + Amazon Aurora 6-copy storage across 3 AZs (up to 128 TiB), Aurora Serverless v2 (ACUs), and Global Database <br> - **Practice:** <br>&emsp; + Connect from Private App EC2 via SSM Session Manager to the isolated RDS endpoint and create test schema/tables <br>&emsp; + Trigger a Manual DB Snapshot, insert/delete test records, and execute a Snapshot/PITR restore flow <br>&emsp; + Compare RDS Multi-AZ failover behavior with Aurora cluster reader/writer endpoints | 11/03/2026 | 11/03/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Learn Amazon DynamoDB data modeling and throughput internals: <br>&emsp; + Primary Keys: Simple (Partition Key) vs. Composite (Partition Key + Sort Key) and hot-partition avoidance <br>&emsp; + Local Secondary Indexes (LSI, 10 GB limit, creation-time only) vs. Global Secondary Indexes (GSI, dynamic) <br>&emsp; + On-Demand (`PAY_PER_REQUEST`) vs. Provisioned (`RCU`/`WCU` with Auto Scaling) capacity modes <br> - **Practice:** <br>&emsp; + Create a DynamoDB table (`fcaj-orders`) with composite key (`CustomerId` HASH, `OrderDate` RANGE) <br>&emsp; + Add a Global Secondary Index (`StatusIndex`) on `OrderStatus` and `TotalAmount` <br>&emsp; + Seed sample items via `aws dynamodb put-item` and retrieve filtered results with `aws dynamodb query` | 11/04/2026 | 11/04/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Learn advanced DynamoDB features and Amazon ElastiCache architectures: <br>&emsp; + DynamoDB Streams (event-driven CDC), Time to Live (TTL zero-WCU expiration), and DAX read-through cache <br>&emsp; + Amazon ElastiCache engines: Redis/Valkey (persistence, replication, sorted sets, Pub/Sub) vs. Memcached <br>&emsp; + Caching patterns: Cache-Aside (lazy loading), Write-Through, and thundering herd/TTL jitter mitigation <br> - **Practice:** <br>&emsp; + Enable Time to Live (TTL) attribute (`expiresAt`) and DynamoDB Streams (`NEW_AND_OLD_IMAGES`) on the lab table <br>&emsp; + Execute `UpdateItem` conditional writes (`ConditionExpression`) and `Scan` vs. `Query` RCU consumption comparison <br>&emsp; + Design an ElastiCache for Redis/Valkey Cache-Aside sequence diagram for high-read session and catalog caching | 11/05/2026 | 11/05/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Learn database security, connection scaling, and lab cost teardown: <br>&emsp; + Securing DB credentials in AWS Secrets Manager vs. hardcoded config files <br>&emsp; + Mitigating Lambda/microservices connection exhaustion using RDS Proxy <br>&emsp; + Cross-service cost awareness for Multi-AZ DB instances, provisioned IOPS, and retained Snapshots <br> - **Practice:** <br>&emsp; + Verify DB Subnet Group isolation using VPC Reachability Analyzer (confirming no IGW path to DB subnets) <br>&emsp; + Export sample DynamoDB query benchmarks and RDS connection diagnostics into lab notes <br>&emsp; + Delete the lab RDS instance (skipping final snapshot or cleaning snapshots), DynamoDB table, and unused EBS volumes | 11/06/2026 | 11/06/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Week 6 Achievements:

* **Purpose-Built Database Strategy:**
  * Established architectural selection criteria across AWS data stores:
    * Selected Amazon RDS/Aurora for transactional ACID compliance, complex relational joins, and strict schema integrity
    * Selected Amazon DynamoDB for predictable single-digit-millisecond key-value/document access at massive horizontal scale
    * Selected Amazon ElastiCache (Redis/Valkey or Memcached) for sub-millisecond read caching, session state, leaderboards, and distributed rate limiting
  * Mapped operational scaling and connection management patterns:
    * Evaluated RDS Proxy for pooling bursty serverless/microservice TCP connections to prevent relational DB connection exhaustion
    * Distinguished IAM Database Authentication (temporary token auth) from AWS Secrets Manager automated password rotation

* **Amazon RDS & Amazon Aurora Engineering:**
  * Designed High Availability and Disaster Recovery for relational workloads:
    * Distinguished RDS Multi-AZ synchronous standby replication (automatic DNS endpoint failover in 60–120 seconds, zero data loss RPO) from asynchronous Read Replicas (up to 15 replicas for read offload and cross-region promotion)
    * Mastered Automated Backups (`1–35` days retention + S3 transaction log shipping for Point-in-Time Recovery to any second) vs. independent Manual Snapshots
    * Analyzed Amazon Aurora storage separation: 6 copies across 3 Availability Zones auto-healing up to `128 TiB`, Aurora Serverless v2 granular ACUs, and sub-second Global Database replication
  * Deployed and validated an isolated RDS instance hands-on:
    * Provisioned RDS (`--no-publicly-accessible`, KMS encrypted) inside an Isolated DB Subnet Group (`10.0.21.0/24`, `10.0.22.0/24`) protected by `sg-db` accepting traffic solely from `sg-app`
    * Connected via SSM-managed App EC2 instance, executed SQL DDL/DML checks, captured a Manual Snapshot, and validated Snapshot/PITR restore mechanics

* **Amazon DynamoDB Data Modeling & Operations:**
  * Mastered NoSQL key design, indexing, and throughput economics:
    * Designed Partition Keys with high cardinality to prevent hot partitions and Composite Sort Keys (`PK + SK`) for efficient range queries
    * Contrasted Local Secondary Indexes (LSI, same Partition Key, `10 GB` item collection cap, immutable after creation) with Global Secondary Indexes (GSI, independent Partition/Sort Keys and provisioned capacity)
    * Compared On-Demand mode (`PAY_PER_REQUEST`) against Provisioned RCU/WCU with Auto Scaling and DAX microsecond read caching
  * Implemented DynamoDB CLI CRUD, indexing, and automation features:
    * Created table `fcaj-orders` with composite key (`CustomerId`, `OrderDate`) and GSI `StatusIndex`
    * Executed `aws dynamodb put-item`, `get-item`, `query`, and conditional `update-item` (`ConditionExpression`), confirming `Query` efficiency over full-table `Scan`
    * Enabled TTL (`expiresAt`) for zero-WCU expired-item deletion and DynamoDB Streams (`NEW_AND_OLD_IMAGES`) for event-driven CDC triggers

* **In-Memory Caching with Amazon ElastiCache:**
  * Architected low-latency caching layers reducing database load:
    * Compared ElastiCache for Redis/Valkey (Multi-AZ replication, AOF/RDB persistence, sorted sets, Pub/Sub) with Memcached (multi-threaded horizontal key-value sharding)
    * Applied Cache-Aside (lazy population on cache miss + randomized TTL jitter) and Write-Through synchronization strategies while guarding against cache stampedes

* **Key Takeaways:**
  * Mastered matching data access patterns to purpose-built AWS databases instead of forcing every workload into a single relational database
  * Enforced strict network isolation on relational databases (`--no-publicly-accessible`, Isolated DB Subnets, Security Group chaining) alongside PITR and Snapshot durability
  * Built hands-on experience designing DynamoDB composite keys, GSIs, Streams, and conditional operations via AWS CLI
  * Prepared persistent data stores and DynamoDB Streams to drive Serverless and event-driven APIs (Lambda, API Gateway, SQS, SNS, EventBridge) in Week 7
