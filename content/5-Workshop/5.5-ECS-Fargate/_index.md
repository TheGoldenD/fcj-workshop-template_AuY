---
title: "Deploy AI Inference with Amazon ECS and AWS Fargate"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases: ["/5-workshop/5.5-configure-cloudfront/"]
---

**On this page:** [Optional build](#part-5-5-3) · [ECR](#part-5-5-4) · [Task settings](#part-5-5-6) · [Inference](#part-5-5-8) · [Lifecycle](#part-5-5-9) · [Errors](#part-5-5-10)

## 5.5.1 Package the inference environment {#part-5-5-1}

To reproduce a prediction, you need the same model weights, image decoder, preprocessing code and runtime. The RC8 container packages them together. Record its image digest so you can identify the exact build that processed the image.

## 5.5.2 Why use a standalone task? {#part-5-5-2}

E1 processes one image at a time. The dispatcher starts a standalone ECS task on Fargate for each admitted job. The worker exits after handling at most one message. This avoids keeping a worker running between requests, but the reviewer waits for the container to start on each run.

**If you’re tracing an existing run**, skip the optional build and go directly to [the ECR digest](#part-5-5-4).

## 5.5.3 Optional: reproduce the RC8 build {#part-5-5-3}

Read `offline/rc8/Dockerfile` from top to bottom. The base image pins Python 3.13 slim by digest. The build checks ARM64, installs local wheels with hash verification and runs `pip check`. It copies the model bundle, deployment metadata, `aws_job.py` and `queue_worker.py`. The entry point starts the consumer as UID 10001. Offline model loading prevents a runtime download from silently changing the model.

Use the prepared machine described in `offline/rc8/README.md`. It needs the cached base, RC7, private weights, the locked ARM64 wheels and validation fixtures. The build script prepares the context including generated files. Running Docker directly against a fresh clone omits those inputs. If the candidate already exists, begin with validation.

```sh
.venv/bin/python -IB offline/rc8/build.py
sh offline/rc8/validate.sh
.venv/bin/python -IB offline/check_ci.py
```

Record the validation directory and inspect its scan using `offline/rc8/scan.sh`. A passing local run establishes behavior on that machine. The ECR record and deployed task definition are separate evidence.

## 5.5.4 Match the ECR image to the running task {#part-5-5-4}

In Sydney, open **Amazon ECR → Private repositories**. Select the inference repository shown below. Start from the task definition’s pinned digest rather than the most recent tag. The following command only reads the image metadata. Set `RELEASE_TAG` to the approved tag first.

```sh
REPO=marstriage-ai/dev/inference
aws ecr describe-images --region ap-southeast-2 --repository-name "$REPO" --image-ids imageTag="$RELEASE_TAG" --query 'imageDetails[0].imageDigest'
```

If the tag points to a multi-platform index, open its Linux/ARM64 entry. Compare the task’s full digest with the corresponding index or manifest. A tag can refer to a different build later.

1. Identify model `segformer-b0-e1-20261201`. Distinguish the private model bundle from the Lambda packages in 5.3.
2. Locate the approved worker image in ECR. Match its digest to the deployment configuration and inspect the scan for that digest. A tag alone cannot identify the release reliably.

![The marstriage-ai/dev/inference ECR repository lists the 385.56 MB SegFormer-B0 E1 RC8 image.](../../images/5-Workshop/console/ecr-images.jpg)

*The marstriage-ai/dev/inference ECR repository lists the 385.56 MB SegFormer-B0 E1 RC8 image.*

## 5.5.5 Find the worker in the ECS cluster {#part-5-5-5}

Each **task definition** describes a version of the worker. A **task** runs that version once. An ECS service would try to maintain a desired task count, so E1 uses standalone tasks instead. Look under **Tasks** even if **Services** is empty.

Open **Clusters → marstriage-ai-e1-dev → Tasks** and check both running and stopped work in the relevant window. For a past run, use CloudWatch and saved task metadata if ECS no longer lists it.

## 5.5.6 Check the task definition {#part-5-5-6}

Compare the task definition in `integration/worker.tf` with the table. Check the execution role for image pulls and logging, and the task role for data access.

| Setting | Reference value |
|---|---|
| Runtime | AWS Fargate · Linux/ARM64 |
| CPU | 2048 units (2 vCPU) |
| RAM | 4096 MiB (4 GiB) |
| Network | awsvpc |

![E1 worker revision 1 uses Fargate, Linux/ARM64, awsvpc networking, 2 vCPUs and 4 GiB of memory.](../../images/5-Workshop/console/ecs-definition.jpg)

*E1 worker revision 1 uses Fargate, Linux/ARM64, awsvpc networking, 2 vCPUs and 4 GiB of memory.*

![The worker Image field pins a SHA-256 digest. Open the RC8 details in ECR to compare the full digest.](../../images/5-Workshop/console/worker-image.jpg)

*The worker Image field pins a SHA-256 digest. Open the RC8 details in ECR to compare the full digest.*

Check the limits at the task level. A container CPU value of zero does not mean that the worker has no CPU. It shares the task’s two vCPUs. RC8 sets two threads for OpenMP and MKL. Compare peak memory during inference with the 4 GiB allocation, not with the compressed image size in ECR.

| Variable | Verify before launch |
|---|---|
| `QUEUE_URL` | Matches the E1 inference queue in Sydney. |
| `JOBS_TABLE` | The worker and API use the same job records. |
| `MAX_MESSAGES=1` | The batch handles at most one message during this execution. |
| `EXPECTED_ACCOUNT_ID` | The account matches the intended development environment. |
| `AWS_EC2_METADATA_DISABLED=true` | The SDK skips EC2 instance metadata lookup. The task role supplies application permissions. |

## 5.5.7 Check network access and IAM roles {#part-5-5-7}

In `awsvpc` mode, inspect the task network interface, its VPC, subnet routing and security groups. Verify DNS and the outbound path to each dependency through the actual routes or endpoints. An S3 upload from a laptop does not prove that the subnet can reach ECR. The polling worker needs no public inbound web port for this job.

Before the process starts, the **execution role** supports image pull and log initialization. After startup, the **task role** supports SQS, S3 and DynamoDB calls. Compare the RC8 startup line with `uid=10001`, `NoNewPrivs=1`, `caps=0` and `root=ro`. These describe the running process. They do not establish whether its AWS permissions are correct.

## 5.5.8 Inspect each inference stage {#part-5-5-8}

![The worker resizes an S3 image and passes it to SegFormer. Class scores produce a mask and uncertainty maps for storage in S3.](../../images/5-Workshop/guides/inference-en.svg)

*Figure 5.5.1. The mask shows the most likely class at each pixel. The review score summarizes the pixels with the highest raw entropy.*

1. Match the SQS job ID to the DynamoDB record. Check the conditional claim and read the pinned input version from S3.
2. In `bundle/predict.py`, follow the conversion to RGB. The worker preserves the aspect ratio and pads the resized image to 256 × 256. The browser’s crop happens earlier.
3. Compare the predicted mask with the entropy map. The mask shows which class the model chose. Entropy helps you see where several classes competed.
4. Check the 13 files and `completed.json` in S3. Confirm the worker recorded `SUCCEEDED` before acknowledging the SQS message. [Section 5.7](../5.7-system-integration-and-testing/#part-5-7-4) explains how to inspect the files.

### Worked example · Why two maps can disagree

A pixel labeled **big rock** can have low entropy but a high terrain concern score. The model may be confident about the class while the project assigns that class a high weight. Use raw entropy to prioritize review and the overlay to check the boundary.

## 5.5.9 Trace an On-demand run {#part-5-5-9}

![The dispatcher starts the ECS task and verifies its stop. The observer monitors the deadline and can request a stop.](../../images/5-Workshop/guides/task-lifecycle-en.svg)

*Figure 5.5.2. The dashed path monitors the task independently. The dispatcher checks the task ARN before it releases the execution slot.*

The dispatcher waits for the observer’s heartbeat while the slot is `ARMED`. An unused reservation expires after 115 seconds. The conditional transition to `SPENT` allows only one dispatcher invocation to use it. If launch confirmation is missing, check the original task record before considering another launch.

1. Check worker subnet connectivity to ECR, S3, SQS, DynamoDB and CloudWatch Logs. If the task stops before starting, inspect its stop reason and image pull permissions.
2. In E1.73 On-demand, let the dispatcher call `RunTask`. Avoid launching an extra copy manually. Follow ECS from PENDING through RUNNING to STOPPED.
3. Compare container exit code, application state and S3 results. The worker reads the ID from SQS, loads the image, runs inference and saves outputs. Confirm success only when the record says `SUCCEEDED` and the files match as in 5.7.

**Check two separate outcomes.** `SUCCEEDED` tells you the worker saved the results. ECS `STOPPED` tells you the task exited. Only after confirming that exact task does the dispatcher mark the slot `FINISHED`. The 12-minute budget starts before `RunTask`. At 630 seconds the observer requests a stop if the task is still running. Record the actual stop time.

## 5.5.10 Diagnose by the last successful step {#part-5-5-10}

| Observation | Evidence to collect |
|---|---|
| No task after upload | Compare admission, heartbeat and dispatcher logs before looking for model errors. |
| Image pull failed | Check ARM64 manifest, pinned digest, execution role and network path to ECR and S3. |
| Suspected memory exhaustion | Capture the container reason, exit code and available memory metrics. An exit code alone is inconclusive. |
| Zero messages received | Verify queue URL, region, visible messages and whether another consumer already holds the message. |
| S3 write denied | Match the failed key and requested action to the task role and bucket policy. Preserve any partial output for diagnosis. |

### Lab · Reconstruct the last task

Use the exact task ARN from the dispatch record. A cluster can contain several short runs within minutes. Choosing the latest row by time alone can pair the wrong exit code with your job.

```sh
aws ecs describe-tasks --region ap-southeast-2 \
  --cluster marstriage-ai-e1-dev --tasks "$TASK_ARN" \
  --query '{tasks:tasks[].{revision:taskDefinitionArn,state:lastStatus,created:createdAt,started:startedAt,stopped:stoppedAt,reason:stoppedReason,exit:containers[].exitCode},failures:failures}'
```

Start with `failures`. An empty task list does not demonstrate a normal stop. If a task is returned, match the revision and examine the timestamps in order. A missing start time directs attention to provisioning. If the process started and exited with zero, still check the batch count. A worker can finish without receiving the intended message.

**E1.72 background references**

- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
- [services/research_v1/inference/queue_worker.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/queue_worker.py)
