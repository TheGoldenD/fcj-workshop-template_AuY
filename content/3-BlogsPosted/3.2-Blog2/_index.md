---
title: "Blog 2"
date: 2026-12-22
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Amazon Bedrock AgentCore: Connecting AI Agents to Tools with MCP

AI agents need access to APIs and business systems to perform tasks. MCP standardizes this connection through a host, client and server, while Amazon Bedrock AgentCore provides components for deploying and operating tool integrations on AWS.

### Key components

- **AgentCore Gateway:** exposes existing REST APIs, Lambda functions or MCP servers through a unified MCP interface. API schemas can be stored in S3.
- **AgentCore Runtime:** hosts custom MCP servers packaged as container images in Amazon ECR.
- **Cognito and AgentCore Identity:** support inbound authentication and outbound credentials, respectively.
- **MCP client:** discovers tools using `tools/list` and invokes them using `tools/call`.
- **CloudWatch:** monitors requests, errors and latency.

### Benefits and considerations

Gateway is useful for integrating existing tools quickly; Runtime suits custom logic. They can be combined but need not be used together for every request. Limit tool permissions, validate inputs, protect against prompt injection and require confirmation for sensitive actions.

### Architecture diagram

![Amazon Bedrock AgentCore: Connecting AI Agents to Tools with MCP](../../images/3-BlogsPosted/blog-2-architecture.png)

*Source: AWS – Generative AI Application Builder on AWS, MCP Server Use Case.*

### References

- AWS – Generative AI Application Builder on AWS, MCP Server Use Case (source article)

**Post link:** [AWS Study Group VN](https://www.facebook.com/share/p/1E5WGguQUK/?)
