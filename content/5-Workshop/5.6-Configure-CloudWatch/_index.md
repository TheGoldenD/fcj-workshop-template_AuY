---
title: "Monitoring with Amazon CloudWatch"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

The dashboard, worker and dispatcher report different milestones. CloudWatch logs show when the worker saved a prediction, while the ECS task record and the DynamoDB slot explain when the next request could start.

[Logs](#part-5-6-1) · [Metrics and alarms](#part-5-6-2) · [Busy slot](#part-5-6-3)

## 5.6.1 Job history in CloudWatch Logs {#part-5-6-1}

The API, dispatcher and worker share the job ID. The dispatcher also records the ECS task ID, which links startup events to the job even before the worker receives its SQS message. The timeline below uses UTC.

![Related records in the API, ECS, CloudWatch, DynamoDB and S3](../../images/5-Workshop/guides/trace-results-en.webp)

*Figure 5.6.1. The job ID and task ARN connect the API request to the worker logs, job status and S3 manifest. The arrows show how to match records, not the sequence of AWS calls.*

![CloudWatch log groups and their retention periods](../../images/5-Workshop/console/log-groups.jpg)

*Figure 5.6.2. The worker and observer logs have a seven-day retention period. The API and dispatcher logs remain available for fourteen days.*

![ECS worker log streams listed by last event](../../images/5-Workshop/console/worker-streams.jpg)

*Figure 5.6.3. The recorded worker stream ends at 09:16:51 UTC. The task ID distinguishes it from nearby runs.*

![Worker log entries for success and the batch summary](../../images/5-Workshop/console/worker-events.jpg)

*Figure 5.6.4. The worker log records a successful job and a batch of one message.*

The first Logs Insights query groups the events for a single job in chronological order. Startup errors before the worker reads the queue may appear only in the task stream.

```text
fields @timestamp, @logStream, @message
| filter strcontains(@message, "JOB_ID_HERE")
| sort @timestamp asc
| limit 100
```

The second query counts matching log lines in five-minute intervals. One job can produce multiple lines, particularly during a retry.

```text
fields @timestamp, @logStream, @message
| parse @message /(?<eventType>Job succeeded|Job failed|Job attempt failed|ERROR|Exception)/
| filter ispresent(eventType)
| stats count(*) as events by bin(5m), @logStream, eventType
```

## 5.6.2 Recorded metrics and proposed alarms {#part-5-6-2}

The dispatcher waits for the ECS task, so its duration includes more than model execution. The observer runs every minute while On-demand is active, even when the queue is empty. Its invocation count cannot represent the number of images processed.

![CloudWatch charts for the dispatcher Lambda function](../../images/5-Workshop/console/dispatcher.jpg)

*Figure 5.6.5. The dispatcher’s duration includes the time it spent waiting for the ECS task to stop.*

![CloudWatch charts for the scheduled observer](../../images/5-Workshop/console/deadline.jpg)

*Figure 5.6.6. The observer runs on a schedule even when no new images arrive.*

| Lambda | Invocations | Mean duration | Errors | Throttles |
|---|---:|---:|---:|---:|
| Dispatcher | 5 | 71.461 s | 0 | 0 |
| Deadline | 179 | 430 ms | 0 | 0 |

The screenshots cover different time windows. Neither function reported errors or throttling in its own window. A normal invocation can still return a busy response, so these counts cannot establish that every submission succeeded.

**Proposed alarms.** Lambda `Errors` and `Throttles` would identify function failures. The age of the oldest SQS message would highlight delays, and a visible DLQ message would indicate a delivery problem. A separate signal for an unconfirmed stop would cover the case where the worker finishes but the slot stays occupied. The records do not confirm that these alarms were deployed.

## 5.6.3 Worker success and slot availability {#part-5-6-3}

The worker logs success before ECS reports `STOPPED` and the dispatcher records `FINISHED`. A short gap is consistent with normal shutdown. A slot that stays `SPENT` after the matching task stops indicates that the dispatcher has yet to reconcile the two records.

In the recorded **E1.73** run, the RC8 startup check passed at 09:16:45.861 UTC. The worker logged success at 09:16:51.859 UTC. These events are **5.998 seconds** apart. That interval includes worker activity between the two log entries and excludes provisioning and shutdown. It does not measure inference alone.

**E1.72 background references**

- [infra/aws-e1/logging.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/logging.tf)
- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
