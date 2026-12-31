---
title: "Authentication and job management"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases: ["/5-workshop/5.3-deploy-backend-ec2/"]
---

In MarsTriage AI, uploading a photograph and accepting it for inference are separate events. The API creates a job first. Only a verified upload can reserve the worker and count toward the daily limit.

[Sign-in and Lambda](#part-5-3-1) · [HTTP requests](#part-5-3-2) · [Job records](#part-5-3-3)

## 5.3.1 Identity and Lambda functions {#part-5-3-1}

Amazon Cognito handles sign-in through OAuth 2.0 with PKCE. The browser keeps the token in memory. Cognito redirects the reviewer to a registered callback URL that includes the application’s host, port and path.

![Cognito sign-in, token validation and job ownership checks](../../images/5-Workshop/guides/03-en.webp)

*Figure 5.3.1. Cognito identifies the reviewer. API Gateway validates the token before the request reaches Lambda.*

API Gateway checks the JWT issuer and audience. The Review API then checks whether the caller has access to the job. A valid token alone does not give one reviewer access to another reviewer’s results.

Three functions share the backend work. The base configuration in `lambda.tf` and the activation settings in `activation/main.tf` together determine the active timeout and concurrency. The E1.73 packaging script associates each handler with its release package and digest.

| Function | Configuration to compare | Evidence after execution |
|---|---|---|
| Review API | 512 MiB, 30 s. Reads identity, checks S3 metadata and requests dispatch. | A job ID and a pinned input version. |
| Dispatcher | 256 MiB, 900 s in active E1.73. Sends the ID and starts the task. | A matching ECS task and a final control phase. |
| Deadline | 128 MiB, 180 s per invocation. Checks the execution independently on a schedule. | A heartbeat tied to the current reservation. |

The following read-only query lists the deployed handler, memory allocation and timeout. It distinguishes the live configuration from the defaults in the source files.

```sh
for suffix in review-api dispatcher deadline; do
  aws lambda get-function-configuration \
    --region ap-southeast-2 \
    --function-name "marstriage-ai-e1-dev-$suffix" \
    --query '[FunctionName,Handler,MemorySize,Timeout,LastUpdateStatus]' \
    --output table
done
```

## 5.3.2 API requests and responses {#part-5-3-2}

The four E1.73 routes separate job creation, upload confirmation, status and retrieval. Returning an ID immediately lets the dashboard poll the same record without keeping an HTTP connection open during inference.

```text
POST /web/jobs
POST /web/jobs/{job_id}/complete-upload
GET  /web/jobs/{job_id}
GET  /web/jobs/{job_id}/results
```

![JWT authorizers attached to API Gateway routes](../../images/5-Workshop/api-authorization.png)

*Figure 5.3.2. API Gateway uses a JWT authorizer to protect the job routes shown here.*

| Request | Response or effect |
|---|---|
| Create | `UPLOAD_PENDING`, a job ID and a temporary PUT URL. No task starts at this stage. |
| PUT to S3 | The browser sends the bytes to the specified key on the S3 host. |
| Complete | Admission returns `UPLOADED` and `input_version_id`. |
| Status | Repeated reads refer to the same job and input version. |
| Results | After success, the API provides access to the [result files](../5.7-system-integration-and-testing/#part-5-7-3). |

The API and the S3 bucket have separate CORS policies. A successful job request does not establish that the browser can upload the file. The example below illustrates the two API exchanges on either side of the S3 transfer. It uses a sample ID and abbreviated values.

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

| HTTP status | Interpretation in E1.73 |
|---|---|
| 400 | Invalid request. A job ID consists of `e173` and 28 lowercase hexadecimal characters. |
| 401 / 403 | Missing or invalid credentials, or access denied by the API or storage service. |
| 409 | Upload conflict, duplicate submission or occupied slot, depending on the response body. |
| 429 | Shared daily admission limit reached. |
| 503 | HOLD mode or unconfirmed dispatch. An existing job may already have been admitted. |

## 5.3.3 Job state and daily quota {#part-5-3-3}

![Job transitions and the separate execution slot in DynamoDB](../../images/5-Workshop/guides/04-en.webp)

*Figure 5.3.3. DynamoDB tracks the job and the shared execution slot separately. The job can succeed before the slot becomes available.*

The jobs table uses `job_id` as its key. Fields such as `status`, `input_key`, `input_version_id` and `attempt_count` tie progress to a specific upload. The separate review history preserves the original prediction when a reviewer edits a label.

The control table uses `name` as its key. A single DynamoDB transaction records the accepted version, reserves the slot and increments the quota. An upload that starts at 23:59 but is admitted at 00:01 belongs to the new day in Vietnam (UTC+7). A lost browser response does not reverse that transaction.

**E1.72 background references**

- [services/research_v1/packaging/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/packaging/README.md)
- [infra/aws-e1/lambda.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/lambda.tf)
- [infra/aws-e1/integration/web.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/web.tf)
