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

The proposed solution follows an event-driven AWS architecture so that large image uploads and time-consuming inference do not block the user-facing API. The initial design retains EventBridge and Step Functions; Cognito, explicit job authorization and controlled failure handling are recommended additions. The AWS Region and frontend hosting option remain to be confirmed.

**Architecture**

![Proposed MARSTRIAGE-AI AWS architecture](../images/2-Proposal/mars-triage-aws-architecture.png)

*Proposed architecture using AWS service icons; not a deployed-resource inventory. Solid arrows indicate requests, data or workflow sequence. Dashed arrows indicate control, access or failure paths.*

#### End-to-End Workflow

![Proposed end-to-end workflow](../images/2-Proposal/mars-triage-end-to-end-workflow.png)

*Figure: Proposed end-to-end workflow, from authentication and image upload to inference results and human review.*

1. The user signs in through an Amazon Cognito user pool.
2. The dashboard calls API Gateway over HTTPS using an access token. The JWT authorizer validates the token; an API Lambda function checks job ownership, creates a DynamoDB job record and returns a job ID and short-lived S3 upload URL.
3. The browser uploads the permitted image directly to the private input bucket using the presigned URL; image data does not pass through API Gateway.
4. An S3 Object Created event is matched by an EventBridge rule restricted to the input bucket and approved prefix.
5. EventBridge starts an AWS Step Functions Standard workflow. The workflow checks the job ID/object identity and uses conditional state updates to prevent duplicate processing.
6. A Lambda preprocessing state validates the actual file and prepares the inference input, storing intermediate data in S3 where required.
7. Step Functions starts an ECS task on AWS Fargate using the synchronous RunTask integration and waits for completion. The task pulls the versioned image from ECR and reads the authorized S3 input. A Lambda container remains an alternative if benchmarks justify it.
8. The inference task writes the segmentation mask and uncertainty map to the private results bucket. The workflow validates completion and records output locations, model version, review decision and status in DynamoDB.
9. The dashboard polls the authenticated job API and uses authorized, short-lived presigned GET URLs to retrieve results. Human review updates are stored separately from ground truth.

#### AWS Services Used

| AWS service | Planned purpose |
|---|---|
| Amazon Cognito | Authenticate users and issue tokens. |
| Amazon API Gateway and AWS Lambda | Authorize requests, validate job ownership and provide upload, job-status and review APIs. |
| Amazon S3 | Store inputs, intermediates and results privately with encryption, scoped access and lifecycle rules. |
| Amazon EventBridge | Route filtered S3 upload events to the workflow. |
| AWS Step Functions | Orchestrate durable asynchronous execution, retry transient errors and record final job state. |
| Amazon ECS and AWS Fargate | Run a containerized inference task on demand in private VPC subnet(s), without a public IP. |
| Amazon ECR | Store versioned inference images. |
| Amazon DynamoDB | Store job identifiers, ownership, states, results metadata and review decisions. |
| Amazon SQS | Receive EventBridge target-delivery failures in a dead-letter queue (DLQ). |
| Amazon CloudWatch | Collect API, workflow and inference logs and metrics; alert on errors and failed jobs. |
| AWS IAM and Amazon VPC | Isolate service permissions and restrict worker network access. |
| Amazon Bedrock (optional) | Grounded result explanation, only after MVP validation and cost approval. |

#### Component Design and AWS Well-Architected Considerations

- **Security:** require Cognito access tokens and API-side ownership checks; block public S3 access, encrypt objects and metadata, use short-lived object-specific presigned URLs, configure restricted CORS and separate least-privilege API, workflow, ECS task and execution roles. Use GitHub Actions OIDC instead of long-lived access keys.
- **Reliability:** use an explicit state model (awaiting upload, processing, succeeded, review required or failed), conditional job claims, bounded retries with backoff for transient failures, and Catch paths that record terminal failures. The EventBridge DLQ is for delivery failures; workflow execution failures require their own error-handling path.
- **Network:** run Fargate tasks in private subnet(s) and configure required access to ECR, S3 and CloudWatch Logs using VPC endpoints or NAT, depending on cost and connectivity requirements. No inbound public worker endpoint is required. Availability Zone selection and network costs will be reviewed before deployment.
- **Performance and cost:** choose Lambda container versus ECS Fargate based on memory, model size, execution duration and measured cost. Keep image transfer outside the API, run inference only on demand, cap concurrency and apply retention rules.
- **Operational excellence:** use structured logs with job IDs, CloudWatch metrics and alarms, versioned containers, reproducible deployment and smoke tests. Record job success rate, execution latency and review rate, and establish cleanup and rollback procedures.

**Architecture references:** [AWS Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/general-design-principles.html) · [API Gateway JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [Step Functions ECS/Fargate integration](https://docs.aws.amazon.com/step-functions/latest/dg/connect-ecs.html) · [ECS VPC endpoints](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/vpc-endpoints.html). Diagram icons: [AWS Labs AWS Icons for PlantUML](https://github.com/awslabs/aws-icons-for-plantuml).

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
| EventBridge, Step Functions and SQS DLQ | Events, workflow state transitions and queue requests. |
| Cognito | Active users and authentication features. |
| VPC | VPC endpoints or NAT and data processing, if required. |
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
