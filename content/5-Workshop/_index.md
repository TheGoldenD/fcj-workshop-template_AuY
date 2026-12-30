---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Overview

**MarsTriage AI** identifies soil, bedrock, sand and large rocks in photographs from Mars rovers. The project brought model inference and human review into one dashboard. A reviewer can compare the predicted terrain mask with the original image and see where the model struggled to distinguish one class from another.

The [AWS environment](5.1-introduction/#part-5-1-1) ran inference on demand in Sydney. The local version supported CPU inference and manual corrections. An offline demo displayed a saved prediction without processing a new image.

The E1.73 environment allowed one task at a time and ten admissions per day across all reviewers. The quota reset at midnight in Vietnam (UTC+7). Each accepted job counted, even if inference later failed.

**Main finding.** The archived E1.73 run on 30 December 2026 delivered all 13 expected files with matching checksums. This confirms that the files arrived intact. The evidence does not establish the accuracy of every predicted boundary, the total time the reviewer waited or the cost of a single run.

## Contents

| Part | Report focus |
|---|---|
| [5.1 · Introduction](5.1-introduction/) | AWS environment and terrain segmentation |
| [5.2 · Project environment and dependencies](5.2-environment-and-resource-preparation/) | Source revisions, dependencies and local dashboard |
| [5.3 · Authentication and job management](5.3-lambda-api-gateway/) | Identity, API requests and admission limits |
| [5.4 · Image storage and job delivery with Amazon S3 and Amazon SQS](5.4-s3-sqs/) | Image versions, retries and the result manifest |
| [5.5 · AI inference on Amazon ECS and AWS Fargate](5.5-ecs-fargate/) | Worker image, inference and task lifecycle |
| [5.6 · Monitoring with Amazon CloudWatch](5.6-configure-cloudwatch/) | Job logs, measured intervals and proposed alarms |
| [5.7 · Integration tests and result review](5.7-system-integration-and-testing/) | Test evidence, predictions and archive integrity |
| [5.8 · Resource usage and cost management](5.8-cleanup-and-cost-management/) | Compute use, billing scope and retained resources |
