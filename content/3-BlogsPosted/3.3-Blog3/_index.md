---
title: "Blog 3"
date: 2026-12-22
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Modernizing KYC with Agentic AI and Amazon Bedrock AgentCore

Know Your Customer (KYC) verifies customer identity and assesses risk. An event-driven multi-agent architecture can help reduce manual processing and coordinate document analysis, fraud detection and compliance checks.

### How it works

- **Amazon MSK and AWS Lambda:** receive KYC events, validate data and trigger AgentCore Runtime.
- **Supervisor Agent:** coordinates five specialist agents for identity verification, document analysis, fraud detection, compliance and risk, and customer experience.
- **Bedrock Knowledge Bases:** retrieve relevant KYC/AML policies using RAG, with documents in S3 and a vector index in OpenSearch Serverless.
- **AgentCore Gateway, Identity and Memory:** connect business tools, manage credentials and retain context.
- **DynamoDB and MSK:** store case results and distribute decision events or alerts to downstream systems.

### Benefits and considerations

The architecture supports parallel processing, scalability and traceability. Protect sensitive data with encryption and least-privilege access, monitor reliability and cost, and require human review for high-risk or uncertain cases. AI assists decision-making rather than replacing accountable reviewers.

### Architecture diagram

![Modernizing KYC with Agentic AI and Amazon Bedrock AgentCore](../../images/3-BlogsPosted/blog-3-architecture.png)

*Source: AWS Architecture Blog – Modernizing KYC with AWS serverless solutions and agentic AI for financial services.*

### References

- AWS Architecture Blog – Modernizing KYC with AWS serverless solutions and agentic AI for financial services
- [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/)

**Post link:** [AWS Study Group VN](https://www.facebook.com/share/p/1GtuCn62aP/?)
