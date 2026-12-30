---
title: "Configure Amazon CloudWatch Monitoring"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

**On this page:** [Log groups](#part-5-6-2) · [Queries](#part-5-6-3) · [Metrics](#part-5-6-4) · [Alarms](#part-5-6-6) · [Busy slot](#part-5-6-7)

## 5.6.1 Trace a missing result {#part-5-6-1}

A reviewer uploaded an image but the dashboard shows no result. Start with the job ID and the time of submission. Use **metrics** to find the affected interval, **logs** to trace the request and the **job record** to check what the application saved. Don’t resubmit while you investigate.

![Check the API, dispatcher, ECS task, worker logs, DynamoDB status and S3 manifest for the same job.](../../images/5-Workshop/guides/trace-results-en.svg)

*Figure 5.6.1. Read the arrows as a checklist, not as service calls. If a record is missing, verify the time window and identifiers before moving on.*

## 5.6.2 Select log groups and streams {#part-5-6-2}

1. In **CloudWatch → Logs → Log groups**, choose Sydney and set the time window to UTC. Record the job ID privately. Use the same alias in each shared screenshot.
2. Find the Review API, dispatcher, observer (`deadline`) and worker groups. Match the worker log stream to the task ID from the dispatcher. In the example, worker and observer logs remain available for seven days and API and dispatcher logs for fourteen.

![CloudWatch log group retention](../../images/5-Workshop/console/log-groups.jpg)

*Check the retention period before treating a missing log as a failed request.*

![Worker log streams in UTC](../../images/5-Workshop/console/worker-streams.jpg)

*For the recorded run, open the worker stream with the last event at 09:16:51 UTC. For a new run, use the task ID rather than the newest stream.*

![Worker success and batch summary](../../images/5-Workshop/console/worker-events.jpg)

*The worker logged “Job succeeded” and reported one message. Check the manifest separately to confirm the browser can retrieve the complete result.*

## 5.6.3 Find a job and check for retries {#part-5-6-3}

In **Logs Insights**, select the log groups for this job and replace `JOB_ID_HERE` with the real ID in your private session. Start with the first event and note the last step you can confirm.

```text
fields @timestamp, @logStream, @message
| filter strcontains(@message, "JOB_ID_HERE")
| sort @timestamp asc
| limit 100
```

If the query returns nothing, check the Region, time zone and retention period. Open the task’s log stream without the ID filter. Startup errors can occur before the worker knows the job ID. The next query counts matching **log lines** by stream, event type and five-minute interval. Retries may produce several lines for one job.

```text
fields @timestamp, @logStream, @message
| parse @message /(?<eventType>Job succeeded|Job failed|Job attempt failed|ERROR|Exception)/
| filter ispresent(eventType)
| stats count(*) as events by bin(5m), @logStream, eventType
```

## 5.6.4 Compare Lambda and queue metrics {#part-5-6-4}

1. In **Metrics → Lambda**, select one function. Compare the sums of `Errors` and `Throttles` with the average `Duration` for the same interval.
2. In **SQS**, check `ApproximateAgeOfOldestMessage` and the visible count in the dead-letter queue. If the backlog grows, look for a failed dispatch or a task that stopped before polling.
3. Compare the timestamps for the same job in the API, dispatcher, observer and worker logs. A successful Lambda invocation alone does not tell you whether the worker saved a result.

![Dispatcher invocation count and duration](../../images/5-Workshop/console/dispatcher.jpg)

*The dispatcher waits for ECS. Its duration includes time outside the model.*

![Scheduled observer invocations in CloudWatch](../../images/5-Workshop/console/deadline.jpg)

*The `deadline` function runs on a schedule, including when no image is waiting. Its invocation count is not an image count.*

## 5.6.5 Interpret the two monitoring windows {#part-5-6-5}

| Lambda | Invocations | Mean duration | Errors | Throttles |
|---|---:|---:|---:|---:|
| Dispatcher | 5 | 71.461 s | 0 | 0 |
| Deadline | 179 | 430 ms | 0 | 0 |

The two screenshots cover different time windows. Read each row independently. A Lambda function can return a busy response without reporting a runtime error. To measure how long a reviewer waited, use the browser timestamps in [5.7](../5.7-system-integration-and-testing/#part-5-7-7).

## 5.6.6 Plan alarms {#part-5-6-6}

**Optional exercise:** In **CloudWatch → Alarms → Create alarm**, preview one metric and record the resource, statistic, evaluation period and intended recipient. The examples below are suggestions. You do not need to create a live alarm.

- Lambda `Errors` and `Throttles` — inspect sums per function. Start with an alert on one error during a monitored demo window.
- Main queue — compare the age of the oldest message with normal dispatch time. For the DLQ, investigate any visible message.
- Deadline — publish a separate signal for an unconfirmed stop and test the notification path with a controlled event. Record who checks the matching task.

## 5.6.7 Investigate a busy slot after success {#part-5-6-7}

In the recorded **E1.73** run, the RC8 startup check passed at 09:16:45.861 UTC. The worker logged success at 09:16:51.859 UTC. These events are **5.998 seconds** apart. That interval includes worker activity between the two log entries and excludes provisioning and shutdown. It does not measure inference alone.

**Try this diagnosis.** The reviewer sees a result, yet the next request reports a busy slot. Match the job ID to its ECS task ARN. Compare the worker’s success event, the ECS `STOPPED` timestamp and the slot’s `FINISHED` update. A short delay between the events is expected. If the task has stopped and the slot remains `SPENT`, preserve both records and ask the operator to reconcile them.

For the handover, include the UTC interval, job alias, last successful step, first missing signal and the next read-only check. Avoid including access tokens, signed URLs or raw personal identifiers in exported screenshots.

**E1.72 background references**

- [infra/aws-e1/logging.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/logging.tf)
- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
