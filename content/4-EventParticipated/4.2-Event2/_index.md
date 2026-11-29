---
title: "Event 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

# Event Participation Report: “AWS FOR SOFTWARE & FINANCIAL SERVICES COMPANIES DAY”

- **Organizer:** Amazon Web Services (AWS)
- **Date:** October 8, 2026
- **Location:** 88 Dong Khoi, Saigon, Ho Chi Minh City
- **Role:** Attendee (First Cloud AI Journey Intern – AWS Vietnam)

---

## 1. Event Overview

**AWS FOR SOFTWARE & FINANCIAL SERVICES COMPANIES DAY** focused on the practical realities of taking **Agentic AI** from initial demo prototypes into production, building AI-ready data foundations, and modernizing enterprise workloads at scale. The event brought together software engineers, solutions architects, data practitioners, and cloud learners across the ISV and Financial Services (FSI) ecosystem. Across three technical sessions, the overarching theme centered on combining **Amazon Bedrock AgentCore**, governed **AI-ready data products**, and agentic migration tooling to turn generative AI into reliable operational value.

## 2. Speakers

- **Dzung Ha – Solutions Architecture (AWS):** Bringing 13 years of software engineering experience, he shared hard-won lessons on overcoming the 46% AI-to-production drop-off rate using Amazon Bedrock and AgentCore.
- **Bình Trần – Senior Solutions Architecture (AWS):** Delivered a sharp perspective on why data underpins every agentic system (*"AI without data is like a gun without ammunition"*), detailing five AI-ready data standards and Vanguard's production principles.
- **Taiki Dang – Solutions Architecture, Migration & Modernize | Security, AWS:** Presented large-scale cloud migration patterns powered by agentic AI, introducing AWS Transform, Kiro (*"migration as a conversation"*), and tight governance via Bedrock AgentCore.

## 3. Key Highlights

### Session 1: From demo to deployment – Solving Agentic AI's toughest challenges (Dzung Ha)

- **The Demo-to-Production Gap:** Roughly **46%** of AI-related applications stall between initial concept and production deployment. By adopting agent frameworks on Amazon Bedrock—with full freedom to choose diverse Foundation Models or plug in custom internal models—teams can shift focus from boilerplate infrastructure plumbing to core business value.
- **Observability, Cost, and Scale/Latency:** Guided by the principle *"You cannot fix what you cannot see,"* engineering observability now means tracking which skills and tools an AI Agent invokes (with Bedrock AgentCore automating repetitive operational plumbing), controlling per-response token costs, and routing traffic intelligently across Regions. To solve sluggish first-turn chatbot responses, teams can classify intent on the opening query and route lightweight tasks to faster, smaller models while reserving heavyweight models for complex reasoning.
- **Data & Context Pipelines (Garbage In, Garbage Out):** Pairing Foundation Models with RAG injects proprietary user and domain insights, while multi-topic conversations require thoughtful context linking. Rather than splitting documents arbitrarily or overusing expensive LLM chunking, structured table-of-contents parsing in code can split sections cleanly on an up-to-date data pipeline.
- **Reliability & Trust:** Organizations must fix their data foundation first (*like tidying a messy house before relying on a robot*), and agents must honestly admit *"I don't know"* instead of fabricating answers that mislead enterprise decisions. Teams must test and re-test relentlessly, while enforcing strict authentication, authorization, and tenant isolation so one user's agent session can never leak another user's data.

### Session 2: Building high-quality data products for AI agents (Bình Trần)

- **5 Standards for AI-Ready Data:** Highlighting that *"AI without data is like a gun without ammunition,"* production agents require data to be **Trusted** (accurate, clean, verified), **Contextual** (meaningfully scoped), **Traceable** (auditable reasoning lineage), **Governed** (explicit role boundaries), and **Operational** (capable of driving real decisions rather than passive reading). Missing even one pillar—especially the **Trusted** foundation—causes AI to *"be wrong with complete confidence."*
- **Vanguard's 8 Principles for AI-Ready Data:** Clear ownership of data and model quality; strong identity and security controls; handling unidentified metadata safely; domain-specific Semantic Layers; curated Ground-truth training/eval examples; automated data quality checks; strict Change Control; and Continuous Evaluation.
- **4 Core Takeaways:**
  - *Data Contracts & Quality:* A single bad fact can poison an entire downstream layer, requiring explicit Data Contracts so both humans and AI interpret semantics accurately.
  - *Traceability & Governance:* Full auditability answering who asked, which agent acted, and exactly which dataset, version, and lineage produced the reasoning.
  - *Context Layer:* Tailoring context layers per domain and linking business metadata with technical metadata.
  - *From Searchable to Actionable:* Build data once and serve every engine and agent efficiently via open table formats like **Apache Iceberg Open API**, alongside exploring the **AWS Data MCP Server** ecosystem.

### Session 3: Migration at scale with agentic AI (Taiki Dang)

- **Why Cloud Migration Remains Difficult:** Maintaining on-premises servers carries steep upfront costs and 6-month to 2-year hardware lead times, making cloud migration far more agile. Yet most large migration initiatives stall after roughly one year due to technical complexity, organizational friction, business impact concerns, and scarce engineering capacity.
- **AWS Transform:** Streamlines the end-to-end migration lifecycle across **Assess**, **Plan**, **Landing Zone** setup, **Convert Network**, **Rehost**, and **Containerize**.
- **Kiro – "Migration as a conversation":** Simplifies complex cloud migration workflows into an interactive, conversational engineering experience.
- **Pairing with Bedrock AgentCore:** Adds strict operational guardrails, visibility, and governance so agentic migration workflows run reliably at enterprise scale.

## 4. Key Takeaways

### Technical Insights

- Productionizing AI goes far beyond prompt engineering: success hinges on **Observability**, disciplined **RAG/context pipelines** (using deterministic code rather than over-calling LLMs), token/latency optimization, and strict **multi-tenant security boundaries**.
- An AI Agent is only as reliable as its **Trusted Data foundation, Data Contracts, Semantic Layer, and open lakehouse architecture (Apache Iceberg)**—poor data causes confident hallucinations.
- Agentic AI is rapidly transforming infrastructure operations themselves, accelerating large-scale **Cloud Migration** through AWS Transform, Kiro, and Bedrock AgentCore.

### Career Development

- Modern Cloud/AI engineers are expected to understand the full vertical stack—connecting **Cloud Infrastructure + Clean Governed Data + Agentic AI + Security**—rather than working in isolated silos.
- Provided clear direction for bridging core AWS internship skills (IAM, VPC, S3, Serverless, Data Lakes) into next-generation GenAI tooling like Amazon Bedrock and AgentCore.

### Professional Approach & Engineering Mindset

- **Foundation before automation:** Always establish clean data, clear IAM boundaries, and tenant isolation before layering autonomous AI behavior on top.
- **Intellectual honesty & continuous verification:** Production systems must fail safely and state uncertainty rather than guessing; rigorous testing, change control, and continuous evaluation are non-negotiable.

## 5. Applying to Work

### Immediate Applications

- **Enforcing data & IAM boundaries in FCAJ labs:** Consistently verify IAM Least Privilege, multi-user data isolation, and input validation across all Serverless and AI integration exercises.
- **Optimizing document parsing & token efficiency:** Apply code-driven section splitting (using document tables of contents) in data pipelines before calling Amazon Bedrock APIs to prevent context overflow and unnecessary token spend.
- **Instrumenting observability early:** Enable Amazon CloudWatch Logs and Metrics from day one to monitor API latency, errors, and token/compute costs in internship prototypes.
- **Disciplined regression testing:** Test and re-test systematically whenever updating prompts, source datasets, or infrastructure configurations.

### Long-Term Development

- Deepen expertise in **Amazon Bedrock AgentCore**, production RAG architectures, and **AWS Data MCP Servers** to build traceable, policy-governed AI agents.
- Study modern **Data Engineering** patterns—Data Contracts, Semantic Layers, and Apache Iceberg on Amazon S3—to deliver reusable data products across analytics engines and AI workloads.
- Practice structured enterprise migration workflows (**Assess → Plan → Landing Zone → Containerize**) to prepare for real-world Cloud Migration engagements.
- Progress toward the holistic skillset of a **Cloud / AI Solutions Architect** capable of balancing innovation velocity, reliability, security, and FinOps discipline.

## 6. Event Experience

### Learning from Industry Practitioners

Listening directly to **Dzung Ha**, **Bình Trần**, and **Taiki Dang** highlighted the real gap between a notebook demo and a production-grade Agentic AI system. Statistics like **46%** of AI projects never reaching production and real architectural lessons from Vanguard reshaped how seriously I view observability and data quality.

### Career Growth Perspectives

Seeing how AWS Solutions Architects frame problems taught me that an engineer's true impact lies not in chasing the newest model, but in aligning business outcomes with secure, cost-aware data and cloud architecture.

### Practical Real-World Knowledge

I gained immediately actionable engineering tactics—such as routing first-turn user queries to right-sized models to keep latency low, chunking documents via deterministic code around table-of-contents structures, and enforcing explicit Data Contracts so agents never hallucinate over ambiguous fields.

### Professional Community

The event fostered an open, energetic learning environment where I connected with AWS engineers, mentors, and peers who share a passion for Cloud and AI, learning how enterprise teams in Vietnam tackle real-world adoption challenges.

### Personal Growth

Attending this event sharpened my architectural critical thinking—training me to ask *"Is the data trusted? What are the agent's security boundaries? Are cost and latency observable?"* before building any AI solution.

## 7. Event Photos

![AWS for Software & Financial Services Companies Day](/images/4-EventParticipated/4.2-Event2/event2-photo.jpg)

## 8. Conclusion

The greatest takeaway from **AWS FOR SOFTWARE & FINANCIAL SERVICES COMPANIES DAY** is that moving **Agentic AI** from demo to production succeeds or fails on fundamentals: **AI-ready trusted data**, end-to-end **observability and traceability**, and strict **security and governance boundaries**. Exposure to practical tooling such as **Amazon Bedrock AgentCore**, **Apache Iceberg**, **AWS Transform**, and **Kiro** gave me a clear, actionable learning roadmap to apply immediately in my FCAJ internship at AWS Vietnam and throughout my future Cloud & AI engineering career.
