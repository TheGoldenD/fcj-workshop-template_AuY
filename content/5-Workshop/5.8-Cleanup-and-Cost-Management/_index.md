---
title: "Resource usage and cost management"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

The project runs inference only when an image arrives. Storage, monitoring and scheduled checks can continue between jobs. The available account screenshots do not isolate the cost of a single MarsTriage AI prediction.

[Estimate](#part-5-8-1) · [Billing](#part-5-8-2) · [Resource status](#part-5-8-3)

## 5.8.1 Compute usage and recurring charges {#part-5-8-1}

The task definition allocates 2 vCPUs and 4 GiB of memory. For an **illustrative 90 billable seconds**, the task would consume 0.05 vCPU-hours and 0.10 GiB-hours. This example uses an assumed duration, not the 5.998-second interval in the worker log. The [AWS Pricing Calculator](https://calculator.aws/) provides a basis for an estimate using Linux/ARM64 rates in Sydney.

| Service | Basis for attribution |
|---|---|
| Fargate | Billable runtime multiplied by task CPU and memory allocations. |
| Lambda | Requests and memory-duration per function, including scheduled invocations. |
| S3 and ECR | Retained object versions and container images, plus applicable requests. |
| API Gateway, SQS and DynamoDB | API calls including polls, queue operations and database reads and writes. |
| CloudWatch and networking | Log ingestion and retention, data transfer and provisioned network resources. |

## 5.8.2 Cost Explorer and AWS Budgets {#part-5-8-2}

The Cost Explorer screenshot covers 30 November to 30 December 2026. The view combines services and applies four filters. An estimate for the project alone would need the same billing dates, Sydney Region, project tags and treatment of credits across both views. Shared or untagged services would still require separate attribution.

![Daily costs across the services included in the filtered account view.](../../images/5-Workshop/console/cost-daily.jpg)

*Daily costs across the services included in the filtered account view.*

Both monthly budgets show USD 2.77 in spending against a USD 100 limit and a forecast of USD 2.90. Because the budgets may overlap, adding the two amounts could count the same usage twice. A budget notification alone does not stop a task.

![The monthly budgets show account spending and a forecast, not the price of one image.](../../images/5-Workshop/console/budget.jpg)

*The monthly budgets show account spending and a forecast, not the price of one image.*

## 5.8.3 End-of-session resource status {#part-5-8-3}

The ECS cluster was active at 20:41 Vietnam time on 30 December 2026, with no running or pending tasks. The screenshot describes the cluster at one moment. It does not identify the task ARN or establish that the E1.73 reservation reached `FINISHED`.

![The ECS cluster remained active with zero running and zero pending tasks.](../../images/5-Workshop/console/ecs-check.jpg)

*The ECS cluster remained active with zero running and zero pending tasks.*

The [SQS snapshot](../5.4-s3-sqs/#part-5-4-2) and ECS summary cover different times. The following counts belong to **E1.72**. They describe the earlier session, not a synchronized measurement of the E1.73 job.

| After E1.72 · 30 Dec 2026 02:45 UTC | Value |
|---|---:|
| ECS RUNNING / PENDING | 0 / 0 |
| SQS visible / in flight / delayed | 0 / 0 / 0 |

Closing a browser does not release cloud resources. A controlled shutdown pauses admissions while the dispatcher and observer monitor existing tasks. Both queues retain Terraform’s `prevent_destroy` protection. The source image version, RC8 digest, completion manifest and relevant logs support later review. There is no record of resource deletion or a final project-only bill.

**E1.72 background references**

- [infra/aws-e1/integration/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/README.md)
