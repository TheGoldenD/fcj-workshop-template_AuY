---
title: "Introduction"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## 5.1.1 AWS environment overview {#part-5-1-1}

MarsTriage AI divides a Mars rover photograph into four terrain classes. In the AWS version, the browser handles image selection and review, while a short-lived Fargate task runs the model. The job ID links the photograph to the prediction, the worker logs and the result archive.

The E1.73 environment ran in **Asia Pacific (Sydney)** (`ap-southeast-2`). Project resources use the prefix `marstriage-ai-e1-dev-`. The function labeled *Observer* in the architecture diagram is the `deadline` Lambda function.

| AWS resource | Name / configuration | Purpose |
|---|---|---|
| **Amazon Cognito** | User Pool · OAuth 2.0 + PKCE | Authenticates the reviewer before submission. |
| **Amazon API Gateway** | HTTP API · JWT · `/web/jobs` | Validates tokens and routes requests to the Review API. |
| **AWS Lambda** | `review-api` | Checks ownership, issues upload URLs and validates the uploaded image. |
| **Amazon S3** | `inputs/jobs/` · `predictions/` | Stores the versioned input, 13 output files and the completion manifest. |
| **Amazon DynamoDB** | `jobs` · `job_id` | Tracks each job and its input version. A separate control table manages the execution slot and daily quota. |
| **AWS Lambda** | `dispatcher` | Checks the reservation, queues the job ID and starts a Fargate task. |
| **Amazon SQS** | `inference-jobs` · Standard + DLQ | Delivers job IDs to the worker and moves repeatedly unprocessed messages to the dead-letter queue. |
| **Amazon ECR** | `marstriage-ai/dev/inference` | Stores the RC8 worker image pinned by digest in the task definition. |
| **Amazon ECS on AWS Fargate** | `queue-worker:1` · ARM64 · 2 vCPU · 4 GiB | Runs SegFormer-B0 on the selected image and writes results to S3. |
| **Amazon EventBridge** | `rate(1 minute)` | Invokes the observer every minute while On-demand is active. |
| **AWS Lambda** | `deadline` | Sends a heartbeat and requests a stop if the task is still running at 630 seconds. |
| **AWS IAM** | `worker-execution` · `worker-task` | Separates image pull and logging permissions from access to data and queues. |
| **Amazon CloudWatch Logs** | `/ecs/marstriage-ai-e1-dev/worker` | Retains worker logs for seven days so reviewers can trace a job. |

## 5.1.2 From sign-in to results {#part-5-1-2}

The browser sends requests to the API but transfers the image and results directly through Amazon S3. The blue arrows show these file transfers. The dashed lines show how the observer continues to monitor the task even after the browser closes.

![AWS workflow from browser sign-in through image review](../../images/5-Workshop/guides/end-to-end-workflow.png)

*Figure 5.1.1. The browser transfers files directly to and from S3. The API handles job status and access to results.*

1. **Amazon Cognito** authenticates the user through OAuth 2.0 with PKCE. The browser receives a token for API calls.
2. **API Gateway** validates the JWT. The Lambda-backed Review API checks access, creates a job record in DynamoDB and returns a temporary upload URL.
3. **The browser** uploads the image directly to S3 using that URL. Once processing finishes, results travel back from S3 to the browser.
4. **Review API** calls `HeadObject` to check the version, size, media type, checksum and encryption. On admission, one DynamoDB transaction pins the image version, reserves the execution slot and increments the daily count.
5. **Review API** invokes the dispatcher asynchronously. The dispatcher verifies the reservation and waits for a matching observer heartbeat.
6. **The dispatcher** sends the job ID to SQS. The worker uses this ID to look up the exact image version.
7. **The dispatcher** calls ECS `RunTask` to launch a Fargate task. SQS holds the job ID while the container starts.
8. **The worker** polls SQS and conditionally claims the job in DynamoDB. If the job has already succeeded, the worker skips inference.
9. **The worker** reads the verified S3 version, runs SegFormer-B0 and saves the 13 outputs and `completed.json` in S3. It records success in DynamoDB before deleting the SQS message.

The dashboard polls the API for status. A job can already be `SUCCEEDED` while its container is shutting down. The dispatcher releases the shared slot only after the [corresponding task stops](../5.5-ecs-fargate/#part-5-5-4). This explains why a reviewer can see a result before the next submission is possible.

## 5.1.3 Terrain segmentation and review {#part-5-1-3}

The team used a SegFormer-B0 model trained on labeled AI4MARS images. It assigns a class to each pixel on a 256 × 256 grid. The color overlay makes small errors visible, especially along the edges of rocks.

![Original terrain beside the colored segmentation mask](../../images/5-Workshop/demo/aws-mask.jpg)

*Figure 5.1.2. The split view places the original terrain beside the model’s segmentation mask.*

| Layer | Meaning |
|---|---|
| **Mask** | Class ID per pixel: 0 for soil, 1 for bedrock, 2 for sand and 3 for big rock. |
| **Confidence** | Calibrated probability of the predicted class. |
| **Entropy** | Higher values indicate that the model assigned similar probabilities to several classes. |

A confident prediction can still follow a shadow instead of the actual edge. The Local dashboard keeps the original mask separate from human corrections. The cloud archive preserves the model output for [comparison and review](../5.7-system-integration-and-testing/).

**E1.72 background references**

- [README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/README.md)
- [services/research_v1/inference/bundle/MODEL_CARD.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/bundle/MODEL_CARD.md)
