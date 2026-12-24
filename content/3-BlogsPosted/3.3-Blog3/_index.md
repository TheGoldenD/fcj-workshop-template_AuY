---
title: "Blog 3"
date: 2026-12-22
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Modernizing KYC with Agentic AI and Amazon Bedrock AgentCore

## 1. Introduction

Financial institutions use Know Your Customer (KYC) checks to verify a customer’s identity and assess risk. Traditional KYC processes often rely on manual checks, scattered data and sequential processing. With agentic AI, specialized agents can work together to analyze applications, cross-check data, detect fraud and support compliance reviews.

## 2. Architecture overview

![Modernizing KYC with Agentic AI and Amazon Bedrock AgentCore](../../images/3-BlogsPosted/blog-3-architecture.png)

*Figure 1. Original architecture diagram. Source: AWS Architecture Blog – Modernizing KYC with AWS serverless solutions and agentic AI for financial services.*

Amazon MSK receives events, AWS Lambda connects system components, AgentCore coordinates agents, a knowledge base retrieves policies, and DynamoDB stores results. Gateway connects the agents to existing financial systems. AI supports decisions. Specialists still review complex or high-risk cases.

## 3. How KYC requests are processed

- **Amazon MSK:** Receives events on the Kafka topics KYC Requests, Documents Uploaded, ID Verification Results and Transaction Events.
- **AWS Lambda:** Checks the event structure, normalizes the data, identifies the case ID and invokes AgentCore Runtime.
- **AgentCore Runtime:** Runs a Supervisor Agent and five specialized agents. The supervisor assigns tasks, runs independent checks in parallel where possible, manages dependencies and combines the results.

## 4. Five specialized AI agents

- **Identity Verification Agent:** Cross-checks personal details, identity documents and verification results against trusted sources.
- **Document Analysis Agent:** Analyzes documents, extracts information and flags missing or inconsistent details.
- **Fraud Detection Agent:** Reviews unusual patterns, transaction data and fraud alerts to help investigators assess the case.
- **Compliance & Risk Agent:** Retrieves KYC and anti-money laundering (AML) requirements, assesses completeness and risk, and recommends further due diligence when necessary.
- **Customer Experience Agent:** Tracks progress and guides customers through submitting missing documents to make the process easier.

## 5. Services that support the agents

Amazon Bedrock provides foundation models for analysis and reasoning. AgentCore Memory retains context, Identity manages credentials, and Gateway connects agents to APIs, Lambda functions and MCP servers. The application must define the tools and the policies that govern how agents work together.

## 6. A KYC knowledge base with retrieval-augmented generation (RAG)

The system stores policy documents, KYC/AML requirements and internal guidelines in Amazon S3. It splits the documents into chunks, adds metadata and converts each chunk into an embedding. Amazon OpenSearch Serverless stores the vector index. Amazon Bedrock Knowledge Bases retrieves relevant passages and supplies them to the agents as context. Teams can update the knowledge base without retraining the model. RAG does not eliminate AI errors, so reviewers still need to check the sources and the passages retrieved.

## 7. Connecting business systems and returning results

AgentCore Gateway connects AWS Lambda to customer management, transaction monitoring, case management, risk and AML systems, and core banking. DynamoDB stores case status, verification results and risk information. Downstream systems receive results through the Kafka topics KYC Decisions, Case Management Events and Fraud Alerts.

For example, when a customer applies to open an account, MSK receives the event and Lambda normalizes the data. The supervisor coordinates identity checks and policy comparisons. The system classifies the application as meeting the requirements, needing more information or requiring specialist review. It then saves the result and sends it to the relevant business systems.

## 8. Benefits and use cases

An event-driven architecture with multiple agents can reduce manual work, run checks in parallel and scale with demand. It helps reviewers trace the evidence behind an assessment and lets teams reuse existing infrastructure. Applications include online account opening, fintech services, AML support, business verification (KYB) and periodic customer reverification.

## 9. Security, monitoring and costs

- **Data security:** Encrypt data, apply least-privilege IAM permissions, limit the data each agent can access, manage the data lifecycle and keep sensitive information out of logs.
- **AI controls:** Check results against trusted sources and business rules, guard against prompt injection, restrict tool permissions and validate arguments. Require human review when evidence is missing, an alert is active or the case carries high risk.
- **Reliability:** Assign each case a unique ID, make processing idempotent so retries do not duplicate work, handle failed events and monitor Kafka consumer lag.
- **Evaluation:** Use CloudWatch and AgentCore Observability to track processing time, throughput, errors, the manual review rate, extraction accuracy, false positives and negatives, and cost per case. Evaluating fraud detection requires verified data.

Costs depend on MSK, model and token usage, AgentCore, Lambda, storage, OpenSearch and verification APIs. To control costs, match the model to the task and tune how often agents call tools and retrieve information from the knowledge base.

## 10. Conclusion

Agentic AI and an event-driven AWS architecture can modernize KYC. Results depend on data quality, business policies, security and human oversight.

### References

- AWS Architecture Blog – Modernizing KYC with AWS serverless solutions and agentic AI for financial services
- [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/)

**Post link:** [AWS Study Group VN](https://www.facebook.com/share/p/1GtuCn62aP/?)
