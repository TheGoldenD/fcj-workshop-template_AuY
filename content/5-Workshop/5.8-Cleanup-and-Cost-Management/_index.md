---
title: "Cleanup and Cost Management"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

**On this page:** [Estimate](#part-5-8-2) · [Cost Explorer](#part-5-8-3) · [Budgets](#part-5-8-4) · [Cleanup](#part-5-8-6) · [Verification](#part-5-8-7)

## 5.8.1 Separate project costs from account totals {#part-5-8-1}

1. Record the start and end of the run, the AWS account scope and the Region. Use the same dates and cost basis in Cost Explorer and AWS Budgets.
2. Report the task’s compute usage separately from storage, logging, API calls and networking. Identify shared services that the project tags do not cover.
3. Compare your estimate with billed usage for the same period. Keep the proposal estimate and the account budget in separate columns.

**What remains after the worker exits?** Fargate stops running the container, but ECR keeps its image. S3 may retain previous versions, CloudWatch retains logs, and the observer can continue to run on schedule. Check these items separately.

## 5.8.2 Estimate a run from measured quantities {#part-5-8-2}

| Service | Quantity to collect |
|---|---|
| Fargate | Multiply billable hours by two vCPU rates and four GiB rates for Linux ARM64 in Sydney. |
| Lambda | For each handler, multiply duration in seconds by allocated GiB, then include request charges. |
| S3, ECR | Track retained GB-months, versions and applicable request charges. |
| API Gateway, SQS, DynamoDB | Count API calls including polling, queue operations and database reads and writes. |
| CloudWatch, network | Check log ingestion, retention, transfer paths and any provisioned networking resources. |

**Practice calculation.** Assume a Linux ARM64 task in Sydney uses 2 vCPUs and 4 GiB for 90 billable seconds. That’s 0.025 hours, or **0.05 vCPU-hours** and **0.10 GiB-hours**. Enter the configuration and duration in the [AWS Pricing Calculator](https://calculator.aws/). Replace the example duration with the billed interval for your run. The worker log interval in 5.6 excludes provisioning and shutdown.

## 5.8.3 Read Cost Explorer {#part-5-8-3}

Open **Billing and Cost Management → Cost Explorer**. Clear inherited filters, select the run dates and group daily costs by service. First save the account-wide view. Add Sydney and the activated project tag in a second view. Check whether credits or shared resources explain differences between the two views.

![Daily costs in Cost Explorer from 30 November to 30 December 2026](../../images/5-Workshop/console/cost-daily.jpg)

*This view combines services and applies four filters. To investigate the displayed total, group by **Service**, select Sydney and review the filters and credits before attributing costs to the project.*

## 5.8.4 Review budget alerts {#part-5-8-4}

Check existing monthly budgets first. In **Budgets → Create budget**, preview a monthly cost budget with the same scope as your cost report. Compare actual and forecast spending and identify who would receive an alert. An alert alone does not stop a running task. Leave creation and notification settings to the account owner.

![Both monthly budgets show USD 2.77 used out of USD 100 and a USD 2.90 forecast. The screenshot does not isolate MarsTriage AI costs.](../../images/5-Workshop/console/budget.jpg)

*Both monthly budgets show USD 2.77 used out of USD 100 and a USD 2.90 forecast. The screenshot does not isolate MarsTriage AI costs.*

## 5.8.5 Reduce avoidable spend {#part-5-8-5}

Start with the resources that remain after a run. List earlier S3 versions, unreferenced ECR images and log groups. Before suggesting a lifecycle rule, identify the exact image digest and input version needed to reproduce the result. Ask the owner how long to retain each item.

## 5.8.6 Clean up in dependency order {#part-5-8-6}

1. In **Local**, export corrections and history. Close the terminal process you started with **Control+C**. Leave shared sessions running.
2. In AWS, match the task ARN with the dispatch record. Confirm ECS `STOPPED` and the slot’s `FINISHED` state before handing the environment back.
3. Check pending and running ECS tasks, the main queue’s visible, in-flight and delayed messages, and the DLQ. Preserve unexpected records for investigation.
4. Record retained resources and the next billing review date. The workshop does not require deleting cloud resources.

**For the operator:** To suspend On-demand, pause new submissions first. Keep the dispatcher and observer running until every active task has stopped. Review any remaining queue messages with the owner. The Terraform configuration protects both queues with `prevent_destroy`. Leave those protections in place.

## 5.8.7 Final verification {#part-5-8-7}

![At 20:41 on 30 December 2026 (UTC+7), the E1 cluster was Active with zero running and zero pending tasks.](../../images/5-Workshop/console/ecs-check.jpg)

*An active cluster can have no running tasks. Match the task ARN to the job rather than relying on this cluster summary.*

Compare the [queue view in 5.4](../5.4-s3-sqs/#part-5-4-3) with the ECS view above. The screenshots capture different times. Record fresh values in one UTC window for your own handover.

**Example only: E1.72 at the end of the session.** These counts describe the earlier run and cannot confirm the state of an E1.73 task.

| After E1.72 · 30 Dec 2026 02:45 UTC | Value |
|---|---:|
| ECS RUNNING / PENDING | 0 / 0 |
| SQS visible / in flight / delayed | 0 / 0 / 0 |

SQS counts are approximate. A queue depth of zero does not prove that the archive is complete or that all charges have stopped.

**Handover:** Save the job alias, verified file count, ECS stop time, slot state and queue counts. List what you kept, who owns it and when to check the bill again. If a check is still open, record the next action and its owner.

**E1.72 background references**

- [infra/aws-e1/integration/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/README.md)
