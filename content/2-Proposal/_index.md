---
title: "Proposal"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# MarsTriage AI
## Uncertainty-Aware Mars Terrain Segmentation on AWS

![Mars terrain illustration](../images/2-Proposal/mars-triage-terrain.jpg)

*Image credit: NASA/JPL-Caltech — Martian Terrain as Viewed in AI4Mars.*

### 1. Executive Summary

If a reviewer can inspect only one in five Mars rover images, **which images should they open first?** MarsTriage AI uses SegFormer-B0 to label terrain and highlight areas where the model is uncertain. The dashboard lets the reviewer compare the original image with the prediction and save a correction without changing the original mask.

In a development experiment, the rule flagged **145 of 690 images (21.01%)**. The flagged set contained **44.53% of all images with an error rate of at least 5%**. A random sample of the same size would include about 21% of those high-error images on average. The team still needs to measure how many errors reviewers actually correct in the same amount of time.

**Project status.** The team has demonstrated CPU inference and human review locally. The proposed AWS trial in Sydney remains on hold. A fresh cloud run must pass the checks in Section 8 before the team can report an end-to-end deployment.

### 2. Problem Statement

#### What's the Problem?

A segmentation mask assigns a class to every pixel. In a rover image, a patch of bedrock can look like a large rock. A cleanly drawn boundary gives the reviewer little indication of where the model was unsure, and even a confident prediction can be wrong. Reviewing every image takes time, but accepting every unflagged image leaves errors unnoticed.

#### The Solution

The model predicts four classes from NASA’s AI4MARS dataset: soil, bedrock, sand and big rock. It produces a terrain mask and a map of uncertainty for each image. The review queue ranks images by a single score, while the map shows the reviewer which areas to inspect.

**Example: bedrock or big rock?** A reviewer notices a patch labeled as a big rock. They compare the overlay with the rover photo and see that the patch is part of a bedrock outcrop. They change its label and export a correction linked to the input image, original prediction and model version. They can also approve a correct mask or reject one that needs further work.

An image below the threshold can still contain errors. The team will audit a random sample of those images. The prototype supports terrain research, not rover navigation.

**Research question:** at the same review workload, how many more errors do reviewers correct when they use uncertainty scores instead of selecting images at random?

#### Benefits and Return on Investment

The team will compare two review queues on images set aside for evaluation. Both will contain the same number of images. One will prioritize uncertainty scores and the other will use random selection. Reviewers will record time spent, and the team will compare each mask with the reference labels before and after correction.

| Question | What to measure |
| --- | --- |
| Does the queue surface more errors? | Percentage of all high-error images found when reviewers open the same number of images. |
| Do reviewers fix more errors? | Net reduction in mislabeled pixels per reviewer-hour, counting any new mistakes. |
| Which errors remain? | Error rates by terrain class in the unflagged sample, especially for big rocks. |
| What does each result cost? | Total trial charges, including failed attempts, divided by jobs with all 13 files verified. |

The experiment can show whether prioritization helps reviewers. A financial return would also require measured time savings, a labor rate and actual operating costs.

### 3. Solution Architecture

The reviewer signs in, uploads one rover image and checks the terrain overlay in the same browser tab. The browser transfers files directly to and from Amazon S3. The Review API tracks the job and authorizes access without waiting for inference to finish.

#### Proposed AWS architecture

![The Review API invokes a dispatcher that queues a job ID in SQS and starts one inference task on Fargate.](../images/2-Proposal/mars-triage-aws-architecture.webp)

[Open the full-size architecture diagram](../images/2-Proposal/mars-triage-aws-architecture.webp)

The design targets Asia Pacific (Sydney), ap-southeast-2. Follow arrows 1–9 for a single job. The dotted path runs independently: it checks whether a task has exceeded its time limit.

#### End-to-End Workflow

![The browser confirms the S3 upload. The Review API verifies the image version, then the dispatcher queues the job ID and starts Fargate. The worker reads the image from S3 and saves 13 output files.](../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

[Open the full-size workflow diagram](../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

**What starts the worker?** The dispatcher makes two separate calls: it sends the job ID to Amazon SQS (6), then calls ECS `RunTask` (7). Uploading the image to S3 does not start the worker.

1. **Sign in.** The reviewer selects a PNG or JPEG and signs in with Amazon Cognito using OAuth 2.0 with PKCE. The dashboard receives an access token for API requests.
2. **Create a job.** The dashboard sends its JWT to Amazon API Gateway. After token validation, the Review API Lambda checks the caller, saves a job record in DynamoDB and returns a job ID and a presigned S3 upload URL.
3. **Transfer files directly.** The browser uploads the image to S3 with a presigned `PUT` URL, then notifies the Review API that the upload is complete. The return arrow shows a later transfer: the browser uses presigned `GET` URLs only after the results are ready.
4. **Verify the uploaded version.** The Review API calls S3 `HeadObject` to check the upload. It records the version ID and SHA-256 checksum. The worker must read that version even if another upload later uses the same key.
5. **Check the job before dispatch.** The Review API invokes the dispatcher Lambda asynchronously. The dispatcher checks the job state, execution lock, daily quota and observer heartbeat in DynamoDB. If a check fails, it does not launch the task.
6. **Queue the job ID.** The dispatcher sends the ID to Amazon SQS. The image stays in S3. SQS moves messages that repeatedly fail processing to the dead-letter queue (DLQ).
7. **Start the worker.** The dispatcher calls Amazon ECS `RunTask` to start one AWS Fargate task. The task pulls the RC8 container image from the private Amazon ECR repository. The job ID waits in SQS while the container starts.
8. **Poll the queue.** The worker polls SQS for a job ID. It uses a conditional write in DynamoDB to claim the job so a repeated message cannot overwrite a completed prediction.
9. **Run inference.** The worker reads the verified image version from S3, runs SegFormer-B0 and saves 13 output files, including the mask, overlay and uncertainty map. It updates the job status in DynamoDB before acknowledging the SQS message.

**Viewing the results.** The dashboard polls the Review API for status. Once the job finishes, the API checks ownership and issues download links. The browser downloads all 13 files from S3, verifies their checksums and displays the overlay. The reviewer can save a correction separately without changing the original prediction.

**Timeout monitoring.** EventBridge invokes the observer Lambda once a minute. The observer records a heartbeat in DynamoDB. When it detects a task that has run for at least 630 seconds (10 minutes 30 seconds), it requests `StopTask`. This leaves 90 seconds in the 12-minute budget at the threshold. The check runs periodically, so the team must record when the task actually stops.

#### AWS Services Used

| Component | Responsibility |
| --- | --- |
| Amazon Cognito and Amazon API Gateway | Cognito handles sign-in with OAuth 2.0 and PKCE. API Gateway validates the JWT on each protected request. |
| AWS Lambda | Run the Review API, the job dispatcher and the timeout observer as separate functions. |
| Amazon DynamoDB | Track ownership, job status, the execution lock, daily quota and observer heartbeat. |
| Amazon S3 | Store the versioned input and 13 outputs. Use presigned links for browser transfers. |
| Amazon SQS | Carry job IDs, not image data. Move repeatedly failed messages to a dead-letter queue. |
| Amazon ECS on AWS Fargate and Amazon ECR | Amazon ECR stores the private RC8 image. Amazon ECS runs the worker on Fargate inside an Amazon VPC. |
| Amazon EventBridge and Amazon CloudWatch Logs | EventBridge invokes the observer once a minute. CloudWatch Logs collects logs from the Lambda functions and ECS tasks. |
| AWS IAM | Assign separate roles to the functions and the worker. |

#### Component Design and AWS Well-Architected Considerations

- **Access:** Keep S3 private and check ownership before issuing links. Verify that a second account cannot retrieve the first user’s files.
- **Recovery:** Use conditional writes in DynamoDB to prevent duplicate claims. If a worker stops after writing only some files, do not publish a partial result. Check the job record and logs before retrying.
- **Operations:** Trace the job ID from the API to the task logs. Verify the observer heartbeat before launching a task and confirm that an overdue task actually stops after the request.

### 4. Technical Implementation

#### Implementation Phases

1. **Prepare the data.** Split images by rover site and drive. Check for duplicate images across splits and ignore unlabeled pixels when scoring predictions.
2. **Select the model.** Compare candidates on validation data. Report mean intersection over union (mIoU), which averages the overlap between predicted and reference regions across classes. Report the big-rock score separately.
3. **Set the review rule.** Average the highest 10% of normalized, uncalibrated pixel entropy values in each model output, including padded areas. Flag a score of at least `0.5229944672944172`. Keep this rule separate from temperature-scaled confidence and freeze it before evaluation.
4. **Verify locally.** Run the CPU model and compare the mask, overlay and uncertainty files with the saved reference. Save a correction and confirm that the original prediction remains unchanged.
5. **Verify on AWS after approval.** Record the job ID, input version, queue message, ECS task ARN and output checksums for one image. Repeat the upload confirmation and check that no second task starts. In a separate timeout test, compare the observer log with the actual ECS stop time.

#### What the reviewer receives

The E1 worker produces **13 files for one input image**. A reviewer can start with the overlay and uncertainty preview. The remaining files let the team check the prediction and inspect the values behind the display.

| Output group | Files | Purpose |
| --- | ---: | --- |
| Resized input, class mask, color mask and overlay | 4 | Compare the model’s labels with the image it processed. |
| Raw entropy array and preview | 2 | Inspect the uncertainty values used for prioritization. |
| Calibrated confidence and entropy, each as an array and a preview | 4 | Inspect confidence without changing the review rule. |
| Terrain concern array and preview | 2 | Explore how class weights affect the display. This is not a safety assessment. |
| Result metadata | 1 | Link the result to the model and processing settings. |

A reviewer’s correction is separate from these 13 files. Keep the source label, prediction and correction distinct. Record the job ID, input version, model digest and decision so another reviewer can reconstruct the change.

#### Technical Requirements

**Worker configuration.** The private RC8 image packages SegFormer-B0 E1 for 256 × 256 inputs. The proposed ECS task runs Linux ARM64 on AWS Fargate with 2 vCPUs and 4 GiB of memory. Before a trial in Sydney (`ap-southeast-2`), review the Terraform plan, record the image digest and test access to ECR, SQS, S3, DynamoDB and CloudWatch Logs.

**Release checks.** Run the unit tests and compare the container’s outputs with the local reference before approving the image. Record the Git commit and ECR digest together. Keep the previous image digest and task definition so the team can roll back if the results differ. A successful build alone does not authorize a cloud run.

**Evidence boundary:** the supplied dashboard shows a saved Sydney result. The AWS captures show configuration, including a Lambda concurrency setting of zero. Neither demonstrates a fresh E1 run. The [deployment readiness notes](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#deployment-readiness) identify outstanding checks for encryption permissions, delayed writes and recovery.

### 5. Timeline & Milestones

The original schedule assigns an evidence requirement to each milestone. These dates describe the plan, not verified completion.

| Planned dates, 2026 | Milestone | Evidence |
| --- | --- | --- |
| 6–12 Nov | Data and design | Dataset split, scope and architecture |
| 13–22 Nov | Model and review policy | Validation comparison and frozen threshold |
| 23 Nov–2 Dec | AWS integration | After approval, match one job ID to its S3 version, ECS task ARN and 13 outputs. Otherwise, list the pending checks. |
| 3–9 Dec | Dashboard and testing | Review export, retry tests and timing records |
| 10–15 Dec | Demo and handover | Reproducible demo, cost review and cleanup record |

The ML team owns the model and evaluation. The AWS deployer owns the runtime configuration and cloud evidence. The frontend team verifies the browser workflow. The project lead reviews the results before authorizing a cloud trial.

### 6. Budget Estimation

**Proposed trial.** At most one task runs at a time. The team budgets 12 minutes per task and 10 jobs per day (UTC+7). That allows 300 jobs in 30 days. If every task used all 12 minutes, the trial would consume 60 task-hours before retries.

**Trial workload.** For the same 300 images, one task per image would take 5 task-hours at 60 seconds per task, 10 at 120 seconds or 25 at 300 seconds. Measure from launch to termination, including startup. These are usage estimates, not a bill.

**Larger workload.** The project’s [cost simulation](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#local-performance-and-cost) assumes **1,000 jobs a day for 30 days**, 30 days of retention and one Fargate task per job with 2 vCPUs and 4 GiB of memory. It models Sydney using illustrative rates. The table shows how much the estimate changes when a task takes longer to start, run and stop.

| Task lifetime | Task-hours per month | Modeled monthly subtotal (USD) |
| --- | --- | --- |
| 60 seconds | 500 | $54.10 |
| 120 seconds | 1,000 | $103.10 |
| 300 seconds | 2,500 | $250.10 |

At 120 seconds, 30,000 jobs consume 1,000 task-hours. The subtotal includes compute and selected storage, request, queue, API, database, function and log ingestion charges. It excludes network infrastructure, data transfer, registry storage, authentication, idle polling and long-term logs, among other costs. These are estimates, not a bill or a verified regional quote.

Before a cloud trial, confirm regional rates in the [AWS Pricing Calculator](https://calculator.aws/), verify budget alert recipients and limit the number of test jobs. Use actual task lifetimes and billing data to calculate cost per successful job, including retries.

### 7. Risk Assessment

| Risk | How the team will detect and address it |
| --- | --- |
| Confident errors escape review | Audit a random sample of unflagged images and report errors by terrain class. |
| Review queue takes too much time | Track the number of flagged images and the minutes spent per image. If the queue exceeds the review budget, compare alternative thresholds on validation data before the next evaluation. |
| A correction overwrites the original | Export a correction, then compare the original prediction’s checksum with its saved value. Retain both versions and the review history. |
| Duplicate or missing outputs | Replay an SQS message and interrupt a test worker. Confirm that each upload version has one complete result set and that the dashboard never displays partial results. |
| Task runs past its time limit | Test with a slow worker. Compare the observer heartbeat, the StopTask request and the actual stop time. Check that a stale heartbeat blocks the next launch. |
| Results exposed to the wrong user | Test access from a second account. Reject unauthorized requests before issuing links. |
| Cloud results differ from the local baseline | Compare the same input, model digest and output files. Investigate differences before accepting the run. |
| Costs continue after testing | Check running tasks, retained versions, logs and network resources against the resource inventory. Verify charges after cleanup. |

If runtime approval remains on hold, the team can demonstrate the local workflow and label saved cloud results separately. A local demonstration does not satisfy the cloud acceptance test.

### 8. Expected Outcomes

#### Technical Improvements

**Model selection.** E1 scored 83.11% validation mIoU, just above E0 at 83.04%. On the primary test split (`test_min3`), E1 achieved 76.97%, compared with 83.35% for DeepLabV3+. E1’s big-rock IoU was 22.88%. The proposal retains E1 for the review experiment because it won the validation comparison, while reporting the stronger test baseline.

**Review results.** The team counted an image as high-error if the model assigned the wrong class to at least 5% of its labeled pixels. The figures below describe which errors were present in the review queue, before any human corrections.

| Measure | Development result |
| --- | ---: |
| Images selected | 145 of 690 (21.01%) |
| Percentage of all high-error images captured by the queue | 44.53% |
| Expected share captured by selecting 145 images at random | 21.01% |
| Share of high-error images outside the selected set | 55.47% |
| Percentage of all big-rock false positives captured by the queue (pixels) | 80.92% |

At the same number of images, the rule surfaced **about 2.12 times as many high-error images** as random selection would on average. It still missed more than half of them. That is why the team will audit unflagged images and measure actual corrections separately.

**Cloud acceptance.** Match the uploaded version to the job record and worker logs. Verify that the owner can retrieve all 13 files and see the overlay in the same tab, and that another account cannot download them. Test saving a correction separately from inference. Record failures, elapsed time, costs and remaining resources.

**Handover.** Provide a sample input, the versioned prediction, a separate correction and the steps to reproduce the local demo. For an approved AWS run, attach the job trace, CloudWatch logs, elapsed time and cleanup record. If the trial stays on hold, list those items as pending.

#### Long-term Value

The original mask, correction and reference labels allow the team to measure whether a review policy improves the result at a fixed time budget. Future experiments can compare thresholds or replace the model without losing the review history. This prototype supports research on rover imagery, not autonomous navigation.

**Sources:** [Project and evaluation results](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#research-results) · [Model card](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/services/research_v1/inference/bundle/MODEL_CARD.md) · [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars).
