---
title: "Deploy the Backend with AWS Lambda and API Gateway"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases: ["/5-workshop/5.3-deploy-backend-ec2/"]
---

**On this page:** [Sign-in](#part-5-3-2) · [Lambda](#part-5-3-3) · [Routes](#part-5-3-4) · [Job records](#part-5-3-5) · [HTTP errors](#part-5-3-6)

## 5.3.1 Trace a request without waiting for inference {#part-5-3-1}

Follow one job from upload to download. The API returns a job ID before inference starts, so the browser can check progress without holding the initial request open. The image goes directly to S3.

API Gateway validates the token and forwards the request to the Review API Lambda. The Review API checks whether the caller can access this job.

## 5.3.2 Cognito and the owner check {#part-5-3-2}

![Authentication and API](../../images/5-Workshop/guides/03-en.svg)

*Signing in establishes your identity. The API checks ownership before it returns a job’s results.*

1. In Cognito, locate the **User Pool** for this environment. It identifies the user directory and token issuer. Open the **App Client** used by the browser and compare its callback URL with the actual origin, port and path. A different port can interrupt the return from sign-in.
2. With PKCE the browser creates a verifier, sends a derived challenge and later presents the verifier when exchanging the authorization code. The application keeps tokens in memory. Use the interface to sign in and keep the tab open during the exercise.
3. Compare the JWT authorizer's issuer and audience with the pool and client. The application then checks the authenticated owner against the configured digest. A valid account can still receive `403`. Knowing an ID alone grants no access to its results.

## 5.3.3 Verify the deployed Lambda functions {#part-5-3-3}

1. In Lambda, filter by `marstriage-ai-e1-dev-`. Identify the API (`review-api`), dispatcher (`dispatcher`) and observer (`deadline`).
2. In `lambda.tf`, compare each ZIP, digest, role and function configuration with the approved release. Locate the job and review tables in the DynamoDB configuration.

| Function | Configuration to compare | Evidence after execution |
|---|---|---|
| Review API | 512 MiB, 30 s. Reads identity, checks S3 metadata and requests dispatch. | A job ID and a pinned input version. |
| Dispatcher | 256 MiB, 900 s in active E1.73. Sends the ID and starts the task. | A matching ECS task and a final control phase. |
| Deadline | 128 MiB, 180 s per invocation. Checks the execution independently on a schedule. | A heartbeat tied to the current reservation. |

Read `lambda.tf` together with `activation/main.tf`. The base configuration alone can show a different timeout or concurrency. Compare the handler names and package digests produced by `ondemand/package.py`, then review changes to execution roles, environment variables and concurrency. Have the operator deploy the reviewed configuration. Confirm the live values under **Configuration** before accepting a request.

Trace each failure to the function that made the call. The Review API invokes the dispatcher asynchronously. The dispatcher calls ECS to start the worker. Check the dispatcher logs if the upload succeeded but no task appeared.

### Lab · Compare a release without invoking it

Use the following read-only query to compare memory, timeout and handler names with the approved release. Check activation settings if the values differ.

```sh
for suffix in review-api dispatcher deadline; do
  aws lambda get-function-configuration \
    --region ap-southeast-2 \
    --function-name "marstriage-ai-e1-dev-$suffix" \
    --query '[FunctionName,Handler,MemorySize,Timeout,LastUpdateStatus]' \
    --output table
done
```

## 5.3.4 Trace the four HTTP routes {#part-5-3-4}

**Follow a single job throughout the workshop.** Start with an existing trace if you have one. For an authorized live run, open the browser’s **Network** panel, follow [5.7.3](../5.7-system-integration-and-testing/#part-5-7-3) once and return here with the job ID. If you only have the source code, follow the example in [5.3.6](#part-5-3-6).

1. Open `integration/web.tf`. Locate the HTTP API, Lambda integration and JWT authorizer. Match issuer and audience to Cognito and check CORS against the frontend origin.
2. Check the four routes below in the approved E1.73 configuration. They may be absent in the public E1.72 checkout.
3. Sign in with Cognito PKCE. On submission, the browser generates a fresh ID starting with `e173`. Check the response for a temporary upload URL.

```text
POST /web/jobs
POST /web/jobs/{job_id}/complete-upload
GET  /web/jobs/{job_id}
GET  /web/jobs/{job_id}/results
```

The browser sends the image to S3 **between the two POST requests**. Keep access tokens and presigned URLs out of your notes and screenshots.

![JWT-protected API routes](../../images/5-Workshop/api-authorization.png)

| Step | What to inspect in the browser Network panel |
|---|---|
| Create | The response has `UPLOAD_PENDING`, a job ID and a temporary PUT instruction. No worker should be required yet. |
| PUT to S3 | Check the destination key, MIME and byte count. The upload goes to a different host from the API. |
| Complete | The API responds with `UPLOADED` and `input_version_id` after admission. |
| Poll | Each response should identify the same job, checksum and version. A poll reads progress without creating new work. |
| Results | After success, compare the returned file set with section 5.7. |

In API Gateway, follow **Routes → Integration** for each method. Check the target Lambda and deployed stage. Compare the allowed origin with the exact browser origin. If the API calls work but the browser blocks the S3 PUT, inspect the bucket's CORS rules separately. Look at the OPTIONS response before diagnosing Lambda.

## 5.3.5 DynamoDB and conditional updates {#part-5-3-5}

![Job state and execution slot](../../images/5-Workshop/guides/04-en.svg)

*The top rows track the job. The bottom row tracks the execution slot. The job can succeed before the slot becomes available.*

In **Explore items**, select the jobs table and look up `job_id`, its partition key. Read `status`, `input_key`, `input_version_id` and `attempt_count` when present. A direct key lookup fits repeated status reads. Keep the review history separate so that modifying a label preserves the original inference.

The control table uses `name` as its key. A single DynamoDB transaction admits the job, reserves the execution slot and increments the daily counter. Two reviewers can both upload an image, but only one can reserve the slot at a time.

### What happens at midnight?

If an upload starts at 23:59 and the API admits it at 00:01 in Vietnam, it counts toward the new day’s quota. Only the admission time determines the date.

If the browser loses the response after admission, look up the original job ID before resubmitting. The job may already have consumed a daily slot.

## 5.3.6 Inspect a response and diagnose errors {#part-5-3-6}

The following example shows the shape of a request and the later completion response. The size, ID and abbreviated values are illustrative. Let the application compute the checksum from the actual file.

```http
POST /web/jobs
Content-Type: application/json

{"request_id":"e1730123456789abcdef0123456789ab","content_type":"image/jpeg","size_bytes":320000,"sha256":"…"}

POST /web/jobs/e1730123456789abcdef0123456789ab/complete-upload
Content-Type: application/json

{}

HTTP/1.1 200 OK
{"job_id":"e1730123456789abcdef0123456789ab","status":"UPLOADED","input_version_id":"…"}
```

Compare the GET response for your existing job with the dashboard. If an upload response is missing, check the job status before you try again.

| Response | Decision |
|---|---|
| 400 | Check the ID format, `e173` followed by 28 lowercase hexadecimal characters. |
| 401 / 403 | Check sign-in, then the owner and the host returning the denial. |
| 409 | Distinguish invalid upload, duplicate submission and an occupied slot using the response message. |
| 429 | Check the shared daily allowance and the admission date in UTC+7. |
| 503 | Distinguish HOLD from unconfirmed dispatch. Check the existing job before attempting a new submission. |

**E1.72 background references**

- [services/research_v1/packaging/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/packaging/README.md)
- [infra/aws-e1/lambda.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/lambda.tf)
- [infra/aws-e1/integration/web.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/web.tf)
