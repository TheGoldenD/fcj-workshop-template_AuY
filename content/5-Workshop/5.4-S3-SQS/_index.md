---
title: "Configure Amazon S3 and Amazon SQS"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases: ["/5-workshop/5.4-host-frontend-s3/"]
---

**On this page:** [Upload](#part-5-4-2) · [Queue](#part-5-4-3) · [Timeouts](#part-5-4-4) · [Retries](#part-5-4-5) · [Verification](#part-5-4-6)

## 5.4.1 Match an image to its job record {#part-5-4-1}

For one JPEG, record the **job ID**, **S3 key** and **version ID**. Use the job ID to find the DynamoDB record, the key to locate the file and the version ID to retrieve the exact bytes the worker processed. Reading the latest version could pair an old mask with a different image.

Open the data bucket in S3. Under **Properties**, check versioning and default encryption. Under **Permissions**, verify Block Public Access. In **Objects**, turn on **Show versions** and find the file for your job.

## 5.4.2 Verify the presigned upload {#part-5-4-2}

A presigned URL lets the browser upload directly to a specific S3 key. The E1 client expects a ten-minute window for the PUT request. Keep the selected file unchanged: re-encoding a JPEG changes its checksum even when the preview looks identical.

| Field | What it protects against |
|---|---|
| `Content-Type`, `Content-Length` | A different media type or a truncated file. |
| `If-None-Match: *` | A PUT replacing an existing current object at the destination. |
| `x-amz-checksum-sha256` | A change in the uploaded bytes. S3 receives the digest encoded in Base64. |
| `x-amz-server-side-encryption` | A mismatch with the required `AES256` setting. |

1. In `s3.tf`, identify the versioned bucket. Use an existing run or the single upload in [5.7](../5.7-system-integration-and-testing/#part-5-7-3). Record the S3 version, size and checksum.
2. Match these values to the Review API’s upload check. If the image passes, the API pins that version in DynamoDB, reserves the slot (`ARMED`) and updates the quota in one transaction.
3. The API invokes the dispatcher asynchronously. Once the observer confirms the reservation, the dispatcher changes it to `SPENT`, sends the job ID to SQS and calls ECS `RunTask`.

Find `inputs/jobs/<job_id>/image.jpg` and the matching prefix under `predictions/`. The screenshots below show E1.72. Use your own job ID for E1.73.

![Versioned input in S3](../../images/5-Workshop/console/s3-input.jpg)

*In this E1.72 example, open the input’s **Versions** tab and compare the version ID with the job record.*

![Result objects and completion manifest](../../images/5-Workshop/console/s3-results.jpg)

*The prefix contains 14 objects: 13 result files and one manifest, `completed.json`. The manifest is separate from the downloaded files.*

**Verify the input without downloading it.** Set the bucket, key and version for the same job. Compare the returned metadata with the API record. S3 reports the checksum in Base64. Convert it to the same format as the recorded SHA-256 before comparing. Do not substitute the ETag.

```sh
aws s3api head-object --bucket "$BUCKET" --key "$INPUT_KEY" --version-id "$VERSION_ID" --checksum-mode ENABLED --query '[VersionId,ContentLength,ContentType,ChecksumSHA256,ServerSideEncryption]'
```

## 5.4.3 Why use a Standard queue? {#part-5-4-3}

**SQS carries the job ID. S3 stores the image.** The dispatcher sends the ID to a Standard queue, then starts the Fargate task in a separate call. When the worker polls the queue, it uses the ID to look up the input version in DynamoDB. A second delivery of the same message need not produce a second prediction.

![The dispatcher sends a job ID to SQS and separately starts the worker. The worker polls SQS, claims the job in DynamoDB and reads the image from S3.](../../images/5-Workshop/guides/queue-delivery-en.svg)

*Figure 5.4.1. Follow the job ID through SQS and the image from S3. The dashed arrow shows where SQS sends a message that exceeds the receive limit.*

1. Match the `job_id` in the example message to the job record. The queue does not carry a presigned URL or image bytes.

   ```json
   {"schema_version": 1, "job_id": "e1730123456789abcdef0123456789ab"}
   ```

2. In `sqs.tf`, check the main queue’s redrive policy. Identify the dead-letter queue (DLQ) and confirm `maxReceiveCount = 5`.
3. Open **Monitoring** to inspect the queue. Do not poll or delete messages manually. Receiving a message would hide it from the worker during the visibility timeout.

![Main queue and dead-letter queue](../../images/5-Workshop/console/sqs-list.jpg)

*Check the main queue and the DLQ together. An empty queue alone cannot tell you whether inference succeeded.*

![SQS visibility and retention settings](../../images/5-Workshop/console/sqs-e1.jpg)

*Compare the queue settings with the table below. The visibility timeout starts when the worker receives a message.*

## 5.4.4 Check queue settings and timeouts {#part-5-4-4}

| Setting | Effect on this exercise |
|---|---|
| Standard | A job may reappear. Check its saved state before performing inference. |
| Long polling · 20 s | A receive call can return early when work arrives. This wait does not delay an available job by 20 seconds. |
| Visibility · 900 s | After receipt the message is temporarily hidden. The worker also sets a 900-second lease when claiming work. |
| Retention · 4 days | Limits how long the main queue keeps a message. It does not control the lifetime of S3 files. |
| SSE-SQS | SQS manages encryption at rest. The task role still needs access to the queue. |
| DLQ · 14 days | A separate queue holds messages moved by the redrive policy for diagnosis. |

## 5.4.5 Count deliveries and inference attempts separately {#part-5-4-5}

Compare `queue_worker.py` with `sqs.tf`. The application allows **three processing attempts** per job. The SQS redrive policy uses **five receives** per message. Receiving a duplicate or failing to claim a job can increase the receive count without running the model. A job may therefore reach `FAILED` before its message appears in the DLQ.

**Example A.** An inference exception occurs after a claim. The worker records `RETRY_PENDING` or `FAILED` based on the attempt counter and requests a visibility change to 60 seconds on that error path. Becoming visible again does not start a new Fargate task. Check the controller before planning recovery.

**Example B.** The worker saves `SUCCEEDED` but deletion of the message fails. On redelivery, the success check lets the consumer acknowledge the message without computing a second mask. Compare the result version and log entries before counting this as two jobs.

## 5.4.6 Verify one complete exchange {#part-5-4-6}

1. Before an isolated run, record the main queue’s visible, delayed and in-flight counts and the DLQ depth. Read the Monitoring view without polling for messages.
2. Use the job ID to match the pinned S3 input version with the worker’s log stream and output prefix.
3. Open `completed.json`. Compare all 13 names and checksums. If a file is missing, keep the manifest and inspect the worker logs before resubmitting.

### Lab · Read queue attributes without receiving a message

Set `QUEUE_URL` to the E1 queue URL shown in the console. Keep the response private if it contains account identifiers. Record the three approximate counts with a timestamp. Repeat after the worker exits and compare both samples with its log stream.

```sh
aws sqs get-queue-attributes --region ap-southeast-2 \
  --queue-url "$QUEUE_URL" \
  --attribute-names VisibilityTimeout MessageRetentionPeriod \
    ReceiveMessageWaitTimeSeconds ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible ApproximateNumberOfMessagesDelayed \
  --query Attributes
```

If a message is in flight, a worker may still be processing it. If the queue is empty but the job remains `UPLOADED`, check dispatch logs, the queue URL and the DLQ before retrying. Use [5.7](../5.7-system-integration-and-testing/#part-5-7-6) to verify the output files.

**E1.72 background references**

- [infra/aws-e1/s3.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/s3.tf)
- [infra/aws-e1/sqs.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/sqs.tf)
- [services/research_v1/dispatcher/dispatcher_e1.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/dispatcher/dispatcher_e1.py)
