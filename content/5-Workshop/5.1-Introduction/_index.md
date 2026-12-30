---
title: "Introduction"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Does the colored mask follow the edge of the rock, or does it include the shadow? Start by comparing the prediction with the original photograph.

In this workshop, you’ll review one image in **MarsTriage AI** and follow it through AWS. By the end, you’ll be able to explain both how the model produced the mask and why you kept or corrected a label.

## 5.1.1 From rover image to terrain map {#part-5-1-1}

A single scene can contain soil, bedrock, sand and large rocks. To locate each terrain type, MarsTriage AI uses **semantic segmentation**. The SegFormer-B0 E1 model assigns one of four classes to every pixel on a 256 × 256 grid. Overlaying the color-coded classes on the photograph reveals where predicted boundaries follow the terrain and where they need a closer look.

![Compare a color mask against the original](../../images/5-Workshop/demo/aws-mask.jpg)

*Choose a boundary you can recognize in both views. You’ll return to it in section 5.7.*

## 5.1.2 Two ways to work with the same image {#part-5-1-2}

- **Local** — On a workstation with the model installed, run inference on the CPU, correct a small region and export the original and revised masks separately. The offline demo lets you explore a prepared example.
- **AWS On-demand** — Sign in, submit the image and follow its job ID until all 13 files arrive. Use that ID to locate the S3 input version, the DynamoDB record and the worker’s CloudWatch logs.

Before comparing the runs, check the crop and padding. If the inputs are misaligned, the same coordinates may point to different terrain.

## 5.1.3 Reading predictions and uncertainty {#part-5-1-3}

SegFormer-B0 was trained on labeled AI4MARS images. Use these three layers to decide where to look more closely.

| Layer | What to check |
|---|---|
| **Mask** | Read the class ID at each pixel: 0 for soil, 1 for bedrock, 2 for sand and 3 for big rock. |
| **Confidence** | Check the calibrated probability of the predicted class. |
| **Entropy** | Look for pixels where several classes have similar probabilities. |

Zoom in on the boundary you chose. Compare it with the entropy map, then check a high-confidence area too. A confident prediction can still be wrong. If you change a label, record which feature in the photograph led you to that decision.

## 5.1.4 AWS architecture and data flow {#part-5-1-4}

Start at **Web browser**. Follow the blue arrows to see where the image and results travel. Then follow the black arrows to see who authorizes the request, queues the job and starts the worker. The dashed arrows show how the observer monitors the task even if the browser closes.

![Nine steps from Cognito sign-in to ECS inference and S3 results](../../images/5-Workshop/guides/end-to-end-workflow.png)

*The browser transfers files directly to and from S3. The API handles job status and access to results.*

### AWS environment overview

Select **Asia Pacific (Sydney)** (`ap-southeast-2`). For the named Lambda functions, tables, queue, task family and roles, add the prefix shown in [5.3](../5.3-lambda-api-gateway/#part-5-3-3). The observer in the proposal appears as `deadline` in Lambda.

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

## 5.1.5 Nine steps from sign-in to results {#part-5-1-5}

### Steps 1–3 · Sign in and upload

1. **Amazon Cognito** authenticates the user through OAuth 2.0 with PKCE. The browser receives a token for API calls.
2. **API Gateway** validates the JWT. The Lambda-backed Review API checks access, creates a job record in DynamoDB and returns a temporary upload URL.
3. **The browser** uploads the image directly to S3 using that URL. Once processing finishes, results travel back from S3 to the browser.

### Steps 4–6 · Validate the upload and queue the job

4. **Review API** calls `HeadObject` to check the version, size, media type, checksum and encryption. On admission, one DynamoDB transaction pins the image version, reserves the execution slot and increments the daily count.
5. **Review API** invokes the dispatcher asynchronously. The dispatcher verifies the reservation and waits for a matching observer heartbeat.
6. **The dispatcher** sends the job ID to SQS. The worker uses this ID to look up the exact image version.

### Steps 7–9 · Run the model and save results

7. **The dispatcher** calls ECS `RunTask` to launch a Fargate task. SQS holds the job ID while the container starts.
8. **The worker** polls SQS and conditionally claims the job in DynamoDB. If the job has already succeeded, the worker skips inference.
9. **The worker** reads the verified S3 version, runs SegFormer-B0 and saves the 13 outputs and `completed.json` in S3. It records success in DynamoDB before deleting the SQS message.

**Review the result.** The browser polls the API. After the API checks ownership, the browser downloads the results from S3 and verifies their checksums. In Local mode, save corrections separately so the original mask remains available for comparison.

**Why does the dashboard still say busy?** The worker may report `SUCCEEDED` before its container exits. The dispatcher waits for the matching ECS task to reach `STOPPED` before releasing the slot. [Section 5.5](../5.5-ecs-fargate/#part-5-5-9) shows how to verify both states.

## 5.1.6 What you should be able to verify {#part-5-1-6}

Choose one job ID. Identify its S3 input version, verify the 13 result files against the manifest and find the matching ECS stop record. Then explain why you kept or corrected one boundary on the mask.

Allow about 20 minutes for the example or 45–60 minutes to trace a run in a prepared environment. Review the [cost estimate](../5.8-cleanup-and-cost-management/) before running on AWS.

**E1.72 background references**

- [README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/README.md)
- [services/research_v1/inference/bundle/MODEL_CARD.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/bundle/MODEL_CARD.md)

**Next · [5.2 Prepare the environment and resources](../5.2-environment-and-resource-preparation/)**
