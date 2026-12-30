---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Overview

Trace one image through **MarsTriage AI**, from the [AWS environment overview](5.1-introduction/#part-5-1-1) to a mask you can review. You’ll use one job ID to check which image the worker processed, verify the results and confirm when the task stopped.

- **Local:** If the workstation has the model weights, run the CPU example in [5.2](5.2-environment-and-resource-preparation/) and export a correction in [5.7](5.7-system-integration-and-testing/). You do not need an AWS account.
- **Source code or offline demo:** Follow the configuration checks and use the screenshots and recorded results. The demo displays a saved example and cannot run a new prediction.
- **AWS On-demand:** If the operator has enabled E1.73, sign in through the prepared dashboard. Submit one image in [5.7](5.7-system-integration-and-testing/) and use the same job ID throughout the exercise.

**Before you submit:** The E1.73 environment accepts one job at a time and shares ten admissions per day. The quota resets at midnight in Vietnam (UTC+7). Once the API accepts an upload, that request counts even if inference fails.

**Reference run:** Section 5.7 uses the archived E1.73 results from Sydney. Earlier E1.72 examples are labeled separately. You can complete the review without submitting a new job.

## Contents

| Part | What you’ll do |
|---|---|
| [5.1 · Introduction](5.1-introduction/) | Explore the AWS environment and follow an image from sign-in to the terrain mask. |
| [5.2 · Preparation](5.2-environment-and-resource-preparation/) | Choose a setup, check the tools and open the dashboard. |
| [5.3 · Lambda and API Gateway](5.3-lambda-api-gateway/) | Verify who can submit an image and read the job record. |
| [5.4 · S3 and SQS](5.4-s3-sqs/) | Match the upload to its S3 version and follow the job ID through the queue. |
| [5.5 · ECS and Fargate](5.5-ecs-fargate/) | Identify the worker and confirm when its task stops. |
| [5.6 · CloudWatch](5.6-configure-cloudwatch/) | Use logs and metrics to investigate a missing result or a busy slot. |
| [5.7 · Testing and review](5.7-system-integration-and-testing/) | Review a prediction, verify the archive and compare timings. |
| [5.8 · Cleanup and costs](5.8-cleanup-and-cost-management/) | Check costs, close the session and record what remains. |
