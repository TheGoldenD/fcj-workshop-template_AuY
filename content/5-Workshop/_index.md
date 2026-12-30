---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Overview

Use **MarsTriage AI** to review one image of Mars. Start with a rock and its shadow. Check where the model draws the boundary, then trace the prediction back to the exact image the worker read.

### Choose how to follow the workshop

- **Local:** If the workstation has the model weights, run the CPU example in [5.2](5.2-environment-and-resource-preparation/) and export a correction in [5.7](5.7-system-integration-and-testing/). You do not need an AWS account.
- **Source code or offline demo:** Follow the configuration checks and use the screenshots and recorded results. The demo displays a saved example and cannot run a new prediction.
- **AWS On-demand:** If the operator has enabled E1.73, sign in through the prepared dashboard. Submit one image in [5.7](5.7-system-integration-and-testing/) and use the same job ID throughout the exercise.

**Before you submit:** The E1.73 environment accepts one job at a time and shares ten admissions per day. The quota resets at midnight in Vietnam (UTC+7). Once the API accepts an upload, that request counts even if inference fails.

**Reference run:** Section 5.7 uses the archived E1.73 results from Sydney. Earlier E1.72 examples are labeled separately. You can complete the review without submitting a new job.

### What to check for each job

| Question | Start here | Evidence to keep |
|---|---|---|
| Who can submit an image? | [5.3 · Identity and admission](5.3-lambda-api-gateway/#part-5-3-2) | API response and job alias |
| Which image did the worker process? | [5.4 · Signed upload](5.4-s3-sqs/#part-5-4-2) | S3 version and checksum |
| When does compute stop? | [5.5 · Task lifecycle](5.5-ecs-fargate/#part-5-5-9) | Matching ECS stop record |
| How can we trust an output? | [5.7 · Test cases](5.7-system-integration-and-testing/#part-5-7-6) | Verified archive and review notes |

## Contents

1. [Introduction](5.1-introduction/)
2. [Environment and Resource Preparation](5.2-environment-and-resource-preparation/)
3. [Deploy the Backend with AWS Lambda and API Gateway](5.3-lambda-api-gateway/)
4. [Configure Amazon S3 and Amazon SQS](5.4-s3-sqs/)
5. [Deploy AI Inference with Amazon ECS and AWS Fargate](5.5-ecs-fargate/)
6. [Configure Amazon CloudWatch Monitoring](5.6-configure-cloudwatch/)
7. [System Integration and Testing](5.7-system-integration-and-testing/)
8. [Cleanup and Cost Management](5.8-cleanup-and-cost-management/)
