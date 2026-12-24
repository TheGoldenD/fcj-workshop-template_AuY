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

MarsTriage AI is a proposed group project combining computer vision, AWS infrastructure and trustworthy AI. It aims to analyze Mars rover images using semantic segmentation, quantify prediction uncertainty and flag difficult cases for human review. A dashboard will display terrain predictions, uncertainty maps, review recommendations and processing evidence.

The project will use the NASA AI4MARS dataset and a small initial subset of approximately 1,000–2,000 images. The main deliverable is an end-to-end demonstration, supported by measured computer vision performance and reproducible cloud deployment. This is the initial proposal, not a claim of completed implementation.

### 2. Problem Statement

#### What's the Problem?

Terrain segmentation models can identify soil, bedrock, sand and large rocks, but challenging images, occlusions and changes in visual conditions may lead to unstable predictions. A system that shows only the final segmentation can hide uncertainty and encourage overconfidence.

#### The Solution

MarsTriage AI will generate a segmentation mask, an uncertainty map and an explainable recommendation to accept the prediction or request human review. Review records will remain separate from the dataset's original ground-truth labels.

The main research question is: **Can uncertainty-aware review reduce errors among automatically accepted predictions without sending too many images for human review?**

#### Benefits and Return on Investment

The proposed workflow can help reviewers prioritize difficult images, improve traceability and measure the trade-off between prediction quality and review workload. It also provides practical experience with AWS-based computer vision and reproducible engineering. Financial ROI is not quantified in the initial proposal; it will depend on observed processing costs and review effort.

### 3. Solution Architecture

The planned architecture is event-driven. The dashboard requests an authorized upload through API Gateway and Lambda. An image uploaded to S3 triggers an orchestration workflow, which preprocesses the input and invokes the inference container. Results and metadata are stored for retrieval and displayed in the dashboard.

**Proposed architecture**

{{< mermaid >}}
graph TD
    U[Web Dashboard] --> A[API Gateway + Lambda]
    A --> S[Amazon S3 - Input]
    S --> E[EventBridge]
    E --> W[Step Functions]
    W --> P[Lambda Preprocessing]
    P --> I[Lambda Container or ECS Fargate Inference]
    I --> R[Amazon S3 - Results]
    I --> D[DynamoDB - Job and Review Metadata]
    R --> A
    D --> A
    A --> U
    W --> C[CloudWatch Monitoring]
    I --> C
{{< /mermaid >}}


#### AWS Services Used

| Service | Planned purpose |
|---|---|
| Amazon API Gateway and AWS Lambda | Provide upload authorization, job creation and results APIs. |
| Amazon S3 | Store original images, segmentation masks and uncertainty outputs. |
| Amazon EventBridge and AWS Step Functions | Coordinate processing events and workflow state. |
| AWS Lambda container or Amazon ECS on AWS Fargate | Perform inference; choose the runtime through benchmarking. |
| Amazon DynamoDB | Store job status, model version, results metadata and review records. |
| Amazon ECR | Store versioned container images. |
| Amazon CloudWatch | Collect logs and metrics and monitor failures and latency. |
| AWS IAM | Enforce least-privilege permissions and support secure CI/CD access. |
| Amazon Bedrock (optional) | Provide grounded explanations only if the MVP is stable and budget permits. |

#### Component Design

- **Image intake:** validate uploaded files and use private S3 storage with presigned URLs.
- **Segmentation and uncertainty:** produce pixel-level terrain predictions and an uncertainty score or map.
- **Review workflow:** set a threshold using validation data; distinguish automatic acceptance from cases needing review.
- **Dashboard:** display original image, mask, heatmap, job status, model version and inference time.
- **Operations:** retain processing evidence, monitor errors and use on-demand resources where suitable.

### 4. Technical Implementation

#### Implementation Phases

1. Audit the NASA AI4MARS dataset, check licensing and select a labeled subset.
2. Prepare image/mask pairs and separate training, validation and held-out test data.
3. Train a segmentation baseline, evaluate it and calibrate review thresholds on the validation set.
4. Implement the AWS upload, preprocessing, inference and results workflow.
5. Build the dashboard and establish CI checks, container packaging and deployment instructions.
6. Test the complete pipeline, measure performance and document the workshop and cleanup procedure.

#### Technical Requirements

- **Data:** approximately 1,000–2,000 initial images; prioritize one rover and well-labeled samples. Ignore unlabeled pixels appropriately during evaluation.
- **Model:** semantic segmentation baseline, pixel-level uncertainty and a review gate. AI4MARS does not provide a ready-made human-review label.
- **Evaluation:** per-class IoU, mIoU, precision/recall and confusion matrix; rejection rate, calibration and residual errors among accepted predictions. Keep the test set independent of threshold selection.
- **Cloud & security:** private S3, presigned upload, IAM least privilege, no hard-coded credentials and monitored job execution.
- **DevOps:** GitHub Actions for lint, pytest and Docker build; version container images by commit SHA in ECR. The planned CD process uses approval, smoke tests and rollback; Terraform or AWS CDK and OIDC-based IAM access are proposed.
- **MVP scope:** dataset audit, segmentation, uncertainty scoring, AWS inference, dashboard, CloudWatch, CI, ECR image and demo. Full human-review queue, risk–coverage analysis, extended calibration, automated CD and Bedrock are stretch goals.
- **Out of scope:** real rover navigation, real-time video, continuous retraining, production SLA and immediate support for all rovers.

### 5. Timeline & Milestones

The original proposal planned the following milestones:

| Planned period (2026) | Deliverable |
|---|---|
| 6–12 November | Dataset audit, proposal, architecture and AWS scope. |
| 13–22 November | Segmentation baseline, evaluation and uncertainty scoring. |
| 23 November–2 December | AWS ingestion, inference, monitoring and ECR. |
| 3–9 December | Dashboard, CI/CD, smoke tests, benchmarks and cost review. |
| 10–15 December | Demo, screenshots, workshop guide, cleanup and report. |

These are planned dates from the initial proposal, not verified completion dates.

### 6. Budget Estimation

The original proposal did not supply a confirmed region, traffic estimate or AWS Pricing Calculator total. The team will establish a maximum budget and calculate costs for the selected configuration before deployment.

| Cost category | Planned estimation basis |
|---|---|
| S3 | Image and result storage, requests and data transfer. |
| API Gateway and Lambda | API volume, function memory and execution duration. |
| EventBridge and Step Functions | Events and workflow state transitions. |
| Lambda container or ECS Fargate | Inference workload, memory, CPU and runtime per image. |
| DynamoDB | Job and review records, read/write requests and storage. |
| ECR and CloudWatch | Image storage, logs, metrics and retention. |
| Bedrock (optional) | Model requests or tokens only if enabled. |
| **Estimated monthly total** | **Pending AWS Pricing Calculator estimate.** |

Use on-demand inference, limited dataset uploads, retention policies and budget monitoring to control costs. Actual costs will be recorded during testing; an estimate is not a billing result.

[AWS Pricing Calculator](https://calculator.aws/)

### 7. Risk Assessment

| Risk | Mitigation |
|---|---|
| Limited data quality or invalid labels | Audit the dataset, retain clean splits and ignore unlabeled pixels. |
| Overconfident predictions | Calibrate the review threshold and compare accepted errors against held-out data. |
| Excess human-review workload | Measure rejection rate and the quality–coverage trade-off. |
| Inference runtime or infrastructure failure | Benchmark runtimes, monitor failures, use controlled retries and preserve job status. |
| Unauthorized data access | Restrict IAM permissions, keep S3 private and avoid long-lived credentials. |
| Cost overruns | Confirm the budget, monitor service usage and clean up unused resources. |
| Time and scope creep | Prioritize the MVP; defer optional Bedrock, advanced evaluation and expanded review features. |

**Contingency:** if cloud inference is not viable under the budget or schedule, benchmark the alternative supported runtime, preserve the local baseline and narrow the demo scope rather than claiming an unverified cloud result.

### 8. Expected Outcomes

#### Technical Improvements

- A reproducible segmentation baseline evaluated on an independent test set.
- An uncertainty-aware recommendation for automatic acceptance or human review.
- A complete AWS demonstration from image upload to dashboard results with job metadata and monitoring evidence.
- A documented deployment, validation and cleanup procedure with CI and versioned containers.

#### Long-term Value

The project will establish a foundation for investigating model reliability, comparing review strategies and expanding to additional rover imagery. It will also produce reusable cloud engineering and workshop materials. The proposed system is a research demonstration, not a rover-navigation or safety-certified system.

**Dataset source:** [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars). The original proposal notes approximately 35,000 images and 326,000 crowd-sourced labels; verify the chosen release and license before use.
