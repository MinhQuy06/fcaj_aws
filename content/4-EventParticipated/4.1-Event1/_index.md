---
title: "Event 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: "AI Agent Talkshow"

## Event Information

- **Date:** September 26, 2026
- **Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City (AWS Office)
- **Role:** Attendee (First Cloud AI Journey Intern)

## Event Objectives

- Outline the industry shift from passive Q&A chatbots toward **AI Agents** capable of autonomous reasoning and execution.
- Clarify the architecture behind a complete AI Agent, focusing on combining Foundation Models with contextual Memory and Tools (Function Calling).
- Illustrate how to implement AI Agents using managed AWS services—centered on **Amazon Bedrock**, Knowledge Bases, and AWS Lambda.
- Connect FCAJ interns with mentors and industry practitioners to discuss Cloud & AI career paths.

## Key Highlights

### From Traditional Chatbots to AI Agents

- **Traditional Chatbot (Static Response):** Operates as a one-way Q&A flow bound by fixed prompts; it cannot independently plan steps or interact directly with external systems.
- **AI Agent (Autonomous Loop):** Runs an iterative cycle of *receive goal → reason → decompose steps → invoke external APIs/tools → verify results*, completing multi-step workflows reliably.

### Core Architecture of an AI Agent

The session broke down four tightly linked building blocks inside an AI Agent:

- **LLM Core (Orchestration Brain):** Evaluates context and decides the next action rather than merely generating plain text.
- **Planning:** Breaks complex requests into clear, ordered actions using techniques such as *Chain-of-Thought* or *ReAct*.
- **Memory (Multi-Tier State):** Separates short-term session history from long-term domain knowledge retrieved via Vector Databases and RAG.
- **Tools (Execution Layer):** Serves as the agent's hands to invoke REST APIs, query databases, or run business logic code.

### Deploying AI Agents on AWS

- **Amazon Bedrock & Agents for Amazon Bedrock:** Enables rapid managed configuration, connecting **Knowledge Bases** for internal document lookup and **AWS Lambda** to execute Action Groups.
- **Guardrails (Safety Layer):** Enforces input/output controls at the service layer to curb hallucinations and prevent sensitive data leakage.

## Key Takeaways

### AI System Design Mindset

- **Problem-first over hype:** Not every workflow requires an AI Agent; stable, deterministic processes are better handled by fixed workflows for lower cost and predictable control.
- **Human-in-the-loop Risk Control:** Before sensitive actions such as modifying or deleting records, architectures must include an explicit human approval gate.

### Technical Architecture

- **Coordinating RAG with Function Calling:** Clearly separated *RAG* (supplying accurate domain facts) from *Function Calling* (delegating scoped code execution), avoiding dumping raw data into prompts.
- **Multi-Agent Decomposition:** Splitting complex domains into specialized agents keeps scopes focused, increases accuracy, and eases maintenance.

## Applying to Work

- **Prototyping Bedrock with Serverless Architecture:** Combine my internship practice in AWS Lambda, API Gateway, and DynamoDB with Amazon Bedrock APIs for automated summarization and classification.
- **Scoping IAM Permissions for Agent Tools:** Apply Least Privilege—every Lambda function backing an agent tool receives access solely to its target table.
- **Standardizing Prompts & Guardrails:** Structure prompts with explicit roles, output schemas, and refusal rules alongside Guardrails to optimize token costs.

## Event Experience

Attending in person on the 26th floor of Bitexco Tower felt far more vivid than reading docs alone: abstract AI Agent concepts came alive inside real cloud operational trade-offs.

### Learning from Speakers and Mentors

- Moving from big-picture architecture to real enterprise scenarios helped me distinguish clean solutions from hidden cost traps when productionizing AI.
- The candid Q&A on *token optimization* and *agent reliability limits* showed that real-world AI demands the same engineering discipline as backend systems.

### Networking and Exchange

- Connected with fellow FCAJ interns passionate about Cloud & AI, swapped AWS lab tips, and heard mentor advice on pairing Cloud Engineering with AI skills.
- The welcoming atmosphere and thoughtful program souvenirs made this early internship meetup truly memorable.

## Event Photos

![AI Agent Talkshow](/images/4-EventParticipated/4.1-Event1/event1-photo.jpg)

## Conclusion

The greatest takeaway was not just the four-component AI Agent blueprint on Amazon Bedrock, but disciplined engineering judgment: start from real problems, enforce tight security boundaries, and govern token costs. That perspective motivates me to pair core AWS internship skills with practical AI development ahead.
