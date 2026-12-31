---
title: "Image storage and job delivery with Amazon S3 and Amazon SQS"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases: ["/5-workshop/5.4-host-frontend-s3/"]
---

Amazon S3 holds the image and the outputs. Amazon SQS carries only a job ID. This separation lets the worker retrieve the exact image the API accepted, even if a later upload uses the same file name.

[S3 uploads](#part-5-4-1) · [SQS retries](#part-5-4-2) · [Results](#part-5-4-3)

## 5.4.1 Versioned input and output objects {#part-5-4-1}

The browser uploads directly to a private, versioned bucket using a presigned URL with a ten-minute upload window. The object key identifies the location, the version ID identifies the upload, and the checksum identifies the bytes. Re-encoding a JPEG can change that checksum without visibly changing the picture.

| Field | What it protects against |
|---|---|
| `Content-Type`, `Content-Length` | A different media type or a truncated file. |
| `If-None-Match: *` | A PUT replacing an existing current object at the destination. |
| `x-amz-checksum-sha256` | A change in the uploaded bytes. S3 receives the digest encoded in Base64. |
| `x-amz-server-side-encryption` | A mismatch with the required `AES256` setting. |

The Review API compares object metadata with the job record. The worker reads the accepted version of `inputs/jobs/<job_id>/image.jpg`. The E1.72 screenshots below show the input and the corresponding result objects under `predictions/`.

![The input object has its own S3 version ID.](../../images/5-Workshop/console/s3-input.jpg)

*The input object has its own S3 version ID.*

![The output prefix contains 13 result files and a separate completion manifest, `completed.json`.](../../images/5-Workshop/console/s3-results.jpg)

*The output prefix contains 13 result files and a separate completion manifest, `completed.json`.*

The metadata query below refers to a particular version. This distinction matters when a result is reviewed after a newer upload.

```sh
aws s3api head-object --bucket "$BUCKET" --key "$INPUT_KEY" --version-id "$VERSION_ID" --checksum-mode ENABLED --query '[VersionId,ContentLength,ContentType,ChecksumSHA256,ServerSideEncryption]'
```

## 5.4.2 Message delivery and retries {#part-5-4-2}

The dispatcher changes the reservation from `ARMED` to `SPENT` after the observer confirms it. It then sends the ID to the Standard queue and calls ECS separately. The queue holds the message while the worker starts.

![The dispatcher starts Fargate independently of SQS message delivery.](../../images/5-Workshop/guides/queue-delivery-en.webp)

*Figure 5.4.1. The dispatcher sends the job ID to Amazon SQS and starts a separate Fargate task. The worker polls SQS. Repeated delivery failures move the message to the dead-letter queue.*

The message contains a schema version and the job ID, with no photograph or presigned URL:

   ```json
   {"schema_version": 1, "job_id": "e1730123456789abcdef0123456789ab"}
   ```

![The main queue and its dead-letter queue (DLQ) hold messages at different stages of delivery.](../../images/5-Workshop/console/sqs-list.jpg)

*The main queue and its dead-letter queue (DLQ) hold messages at different stages of delivery.*

![Visibility starts when the worker receives a message. Retention limits how long SQS stores it.](../../images/5-Workshop/console/sqs-e1.jpg)

*Visibility starts when the worker receives a message. Retention limits how long SQS stores it.*

| Setting | Effect on job delivery |
|---|---|
| Standard | Messages may arrive more than once. The saved job state prevents a completed prediction from running again. |
| Long polling · 20 s | A receive call can return early when work arrives. This wait does not delay an available job by 20 seconds. |
| Visibility · 900 s | After receipt the message is temporarily hidden. The worker also sets a 900-second lease when claiming work. |
| Retention · 4 days | Limits how long the main queue keeps a message. It does not control the lifetime of S3 files. |
| SSE-SQS | SQS manages encryption at rest. The task role still needs access to the queue. |
| DLQ · 14 days | A separate queue holds messages moved by the redrive policy for diagnosis. |

The worker allows **three processing attempts**. SQS moves a message to the DLQ after **five receives** under the redrive policy. A delivery that does not lead to a successful claim still counts as a receive. That difference explains why a job may reach `FAILED` before its message reaches the DLQ.

An exception after a claim leads to `RETRY_PENDING` or `FAILED`. On that path the worker requests a 60-second visibility timeout. A visible message does not launch another Fargate task. If only the acknowledgement failed after `SUCCEEDED`, a later consumer can remove the duplicate without rerunning the model.

## 5.4.3 Queue activity and result integrity {#part-5-4-3}

The SQS counters below are approximate. An empty queue can mean that the worker already received the message or that dispatch never occurred. For an `UPLOADED` job, the dispatcher logs and the DLQ help distinguish these cases. The evidence of a complete result is the set of 13 matching files listed in [the archive verification](../5.7-system-integration-and-testing/#part-5-7-4).

```sh
aws sqs get-queue-attributes --region ap-southeast-2 \
  --queue-url "$QUEUE_URL" \
  --attribute-names VisibilityTimeout MessageRetentionPeriod \
    ReceiveMessageWaitTimeSeconds ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible ApproximateNumberOfMessagesDelayed \
  --query Attributes
```

**E1.72 background references**

- [infra/aws-e1/s3.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/s3.tf)
- [infra/aws-e1/sqs.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/sqs.tf)
- [services/research_v1/dispatcher/dispatcher_e1.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/dispatcher/dispatcher_e1.py)
