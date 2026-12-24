---
title: "Blog 2"
date: 2026-12-22
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Amazon Bedrock AgentCore: Connecting AI Agents to Tools with MCP

## 1. Introduction

AI agents need access to APIs, databases and business tools to carry out tasks beyond answering questions. The Model Context Protocol (MCP) standardizes how they communicate with these systems. Amazon Bedrock AgentCore provides the environment to deploy, authenticate and operate those connections on AWS.

MCP has three parts: the host (the AI application), the client (the component that connects to the server) and the server (which provides tools, resources and prompts). This architecture focuses on AgentCore Gateway, Runtime and Identity.

## 2. Architecture overview

![Amazon Bedrock AgentCore: Connecting AI Agents to Tools with MCP](../../images/3-BlogsPosted/blog-2-architecture.png)

*Figure 1. Original architecture diagram. Source: AWS – Generative AI Application Builder on AWS, MCP Server Use Case.*

The architecture offers two paths. Gateway integrates existing tools, while Runtime hosts a custom MCP server. Cognito authenticates incoming requests, Identity manages credentials for outbound calls, and CloudWatch monitors activity.

## 3. How a tool call works

- **1–2. Business users, client and Cognito:** A user submits a request through the application. Cognito authenticates the user and issues a token for protected requests.
- **3–4. AgentCore Gateway and S3:** Gateway connects existing REST APIs, Lambda functions or MCP servers and makes their tools available through a common MCP interface. S3 stores API schemas, such as OpenAPI definitions, when needed.
- **3–5. AgentCore Runtime and ECR:** Developers build a custom MCP server, package it as a Docker image, push it to ECR and deploy it in Runtime. A request does not have to pass through Gateway and Runtime in sequence.
- **6. AgentCore Identity:** Manages credentials for calls to external systems, such as OAuth 2.0 tokens or API keys. The receiving system must still check permissions.
- **7. Tool invocations:** The client discovers tools with `tools/list`, selects one and invokes it with `tools/call`. The result returns to the AI application.
- **8. CloudWatch:** Tracks logs, request volume, success rates, errors and latency. Operators can configure alarms as needed.

## 4. When to use Gateway or Runtime

**Gateway:** Use Gateway when you already have an API or Lambda function and want to integrate it quickly without building a custom adapter.

**Runtime:** Use Runtime when the server needs custom code, libraries or business logic. To combine the two, register the MCP server running in Runtime as a Gateway target.

## 5. Use cases and deployment considerations

This architecture can support enterprise assistants, data analysis, logistics, customer service and IT operations. For example, an AI agent can check an order’s status by calling an API integrated through Gateway.

Limit tool permissions, separate read and write operations, validate arguments and guard against prompt injection. Require confirmation for consequential actions. Monitor latency, error rates, how often the agent selects the correct tool and the cost per request.

## 6. Conclusion

AgentCore and MCP standardize integrations, make it easier to reuse existing systems and reduce operational work. A complete agentic AI application still needs an AI model, orchestration logic, access controls and testing.

### References

- AWS – Generative AI Application Builder on AWS, MCP Server Use Case (source article)

**Post link:** [AWS Study Group VN](https://www.facebook.com/share/p/1E5WGguQUK/?)
