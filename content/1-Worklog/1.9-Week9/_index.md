---
title: "Week 9 Worklog"
date: 2026-12-14
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Period:** 14/12/2026 – 18/12/2026


### Week 9 Objectives:

- Identify the logs and metrics that help explain a slow or failed image job.
- Separate evidence from the E0 workflow from the checks still needed for E1.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Monitoring scope:** <br>&emsp; - Review the 14 December RC6 security notes. List the E0 logs available for review and the E1 runtime checks that still require approval. | 14/12/2026 | 14/12/2026 | [RC6 security remediation](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/e70edbebae9dd11bf08c8b34b3b0edea05c83848) |
| 3 | **EC2 and Fargate monitoring:** <br>&emsp; - Compare EC2 CPU and status checks with ECS task logs. Identify where to look if an inference container stops unexpectedly. | 15/12/2026 | 15/12/2026 | [EC2 metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html) <br> [ECS logs](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html) |
| 4 | **Tracing one job:** <br>&emsp; - Use a sample job ID to map the API request, DynamoDB status and worker logs. Note how to match timestamps without recording tokens or signed URLs. | 16/12/2026 | 16/12/2026 | [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) <br> [ECS logs](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html) |
| 5 | **Queue backlog:** <br>&emsp; - Compare the age of the oldest SQS message with the number of visible messages. Draft an alarm for a persistent backlog and list the worker logs to check. | 17/12/2026 | 17/12/2026 | [SQS metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html) <br> [CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| 6 | **Integration evidence:** <br>&emsp; - List the evidence needed for a successful E0 run: job status, worker log and seven verified files. Mark missing screenshots and E1 cloud checks as pending. | 18/12/2026 | 18/12/2026 | [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) <br> [ECS logs](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html) |

### Week 9 Achievements:

- I learned how to distinguish a job waiting in SQS from a task that started and then failed.
- I identified which log entries, timestamps and result files would support a workshop test report.
- I kept local E1 checks separate from evidence of a working E0 cloud job.

### Further reading

- [ECS logs](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/using_awslogs.html)
- [SQS metrics](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html)
