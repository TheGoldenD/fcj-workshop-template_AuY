---
title: "AI inference on Amazon ECS and AWS Fargate"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases: ["/5-workshop/5.5-configure-cloudfront/"]
---

The project runs a standalone Fargate task for each accepted image. The task loads the model, processes at most one queue message and exits. This removes the need for an idle inference server, but each submission includes container startup time.

[ECR image](#part-5-5-1) · [ECS settings](#part-5-5-2) · [Inference](#part-5-5-3) · [Task lifecycle](#part-5-5-4)

## 5.5.1 Worker image and model version {#part-5-5-1}

The RC8 container packages `segformer-b0-e1-20261201` with its decoder, preprocessing code and runtime. The task definition references the Amazon ECR image by SHA-256 digest. Unlike a tag, the digest identifies a particular build. For a multi-platform image, the Linux/ARM64 manifest identifies the variant used by Fargate.

```sh
REPO=marstriage-ai/dev/inference
aws ecr describe-images --region ap-southeast-2 --repository-name "$REPO" --image-ids imageTag="$RELEASE_TAG" --query 'imageDetails[0].imageDigest'
```

![The private ECR repository stores the worker image separately from the Lambda packages.](../../images/5-Workshop/console/ecr-images.jpg)

*The private ECR repository stores the worker image separately from the Lambda packages.*

The RC8 build pins the Python 3.13 slim base image, verifies the hashes of the local ARM64 wheels and runs `pip check`. Reproduction depends on the cached base image, RC7 artifacts, private weights and validation fixtures. The build and validation commands below describe that process. The task definition identifies which image actually ran.

```sh
.venv/bin/python -IB offline/rc8/build.py
sh offline/rc8/validate.sh
.venv/bin/python -IB offline/check_ci.py
```

## 5.5.2 Task resources, networking and permissions {#part-5-5-2}

The dispatcher calls `RunTask` instead of maintaining an ECS service. The task definition fixes the compute allocation for a single execution. RC8 uses two threads for OpenMP and MKL within that allocation.

| Setting | Reference value |
|---|---|
| Runtime | AWS Fargate · Linux/ARM64 |
| CPU | 2048 units (2 vCPU) |
| RAM | 4096 MiB (4 GiB) |
| Network | awsvpc |

![The E1 task definition assigns 2 vCPUs and 4 GiB of memory to the Linux/ARM64 worker.](../../images/5-Workshop/console/ecs-definition.jpg)

*The E1 task definition assigns 2 vCPUs and 4 GiB of memory to the Linux/ARM64 worker.*

![The container image field identifies the release by digest rather than by tag alone.](../../images/5-Workshop/console/worker-image.jpg)

*The container image field identifies the release by digest rather than by tag alone.*

The worker uses `awsvpc` networking. Its subnet needs outbound access to ECR, S3, SQS, DynamoDB and CloudWatch Logs. Because the worker polls the queue, it has no need for an inbound web port. The execution role covers image retrieval and log initialization. The task role covers application requests.

| Variable | Role in the worker |
|---|---|
| `QUEUE_URL` | Matches the E1 inference queue in Sydney. |
| `JOBS_TABLE` | The worker and API use the same job records. |
| `MAX_MESSAGES=1` | The batch handles at most one message during this execution. |
| `EXPECTED_ACCOUNT_ID` | The account matches the intended development environment. |
| `AWS_EC2_METADATA_DISABLED=true` | The SDK skips EC2 instance metadata lookup. The task role supplies application permissions. |

The RC8 process configuration specifies `uid=10001`, `NoNewPrivs=1`, `caps=0`, `root=ro`. These values describe the Linux process, while the task role governs access to AWS resources.

## 5.5.3 Image processing and output generation {#part-5-5-3}

![Figure 5.5.1. The worker converts the selected S3 version into a class mask and review layers.](../../images/5-Workshop/guides/inference-en.svg)

*Figure 5.5.1. The worker converts the selected S3 version into a class mask and review layers.*

A conditional write in DynamoDB gives the worker the right to process the job. The worker reads the pinned S3 version, converts it to RGB and resizes it without stretching the scene. Padding fills the rest of the 256 × 256 frame. This happens after the browser crop, so the original photo and the output grid can have different coordinates.

The mask shows the most likely terrain class. Entropy describes how the probabilities are distributed, while the terrain concern layer also uses a weight for each class. A large rock can therefore have low entropy and a high concern score at the same time.

## 5.5.4 Task lifecycle and recovery {#part-5-5-4}

![Figure 5.5.2. The result becomes available before ECS confirms shutdown and the dispatcher releases the slot.](../../images/5-Workshop/guides/task-lifecycle-en.svg)

*Figure 5.5.2. The result becomes available before ECS confirms shutdown and the dispatcher releases the slot.*

The dispatcher waits for the observer’s heartbeat while the reservation is `ARMED`. An unused reservation expires after 115 seconds. The conditional transition to `SPENT` prevents two dispatcher invocations from using the same reservation. The 12-minute budget starts before `RunTask`. At 630 seconds, the observer requests a stop if the task is still running. The request time and the actual exit time can differ.

The worker saves the files and manifest, records `SUCCEEDED` and acknowledges the message. ECS later reports `STOPPED` for the task ARN that the dispatcher recorded. Only then can the slot reach `FINISHED`. These records distinguish a completed prediction from a released execution slot.

| Failure stage | Relevant evidence |
|---|---|
| No task after admission | Reservation, observer heartbeat and dispatcher events. |
| Image pull failure | ARM64 manifest, digest, execution role and network path to ECR and S3. |
| Possible memory exhaustion | Exit reason and memory metrics. An exit code alone is inconclusive. |
| Empty batch | Queue URL, Region and messages held by another consumer. |
| S3 write failure | Object key, requested action, task role and any partial results. |

The ECS query below uses the task ARN from the dispatch record. A cluster’s most recent task may belong to another job. A missing task in the response is not evidence of a normal exit.

```sh
aws ecs describe-tasks --region ap-southeast-2 \
  --cluster marstriage-ai-e1-dev --tasks "$TASK_ARN" \
  --query '{tasks:tasks[].{revision:taskDefinitionArn,state:lastStatus,created:createdAt,started:startedAt,stopped:stoppedAt,reason:stoppedReason,exit:containers[].exitCode},failures:failures}'
```

**E1.72 background references**

- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
- [services/research_v1/inference/queue_worker.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/queue_worker.py)
