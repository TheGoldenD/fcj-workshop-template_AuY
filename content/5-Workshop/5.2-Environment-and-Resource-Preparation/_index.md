---
title: "Environment and Resource Preparation"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

**On this page:** [Tools](#part-5-2-2) · [Source code](#part-5-2-3) · [Terraform](#part-5-2-5) · [Dashboard](#part-5-2-6) · [Troubleshooting](#part-5-2-7)

## 5.2.1 Choose your environment {#part-5-2-1}

For a source review, you only need Git and a text editor. To run **Local**, use a workstation with the Python environment and model weights already installed. To inspect AWS, use your assigned read-only profile. Docker is only required for the optional container build in section 5.5.

## 5.2.2 Install and check tools {#part-5-2-2}

Run only the checks for your chosen path. Use Git for the source review, Python for Local, and the AWS CLI and Terraform for the infrastructure checks. Check Docker only if you plan to build the worker in 5.5.

```sh
git --version
python3 --version
docker version
terraform version
aws --version
```

## 5.2.3 Locate the project files {#part-5-2-3}

```sh
git clone https://github.com/LUONGDUCTHINH/marstriage-ai.git
cd marstriage-ai
git checkout --detach 27c7a0f6c24e2690e6841b7ed3190295dad67736
git rev-parse --short HEAD
ls services/research_v1 frontend/e1-offline infra/aws-e1
```

Record the revision before you start. The public E1.72 source covers the Local dashboard, queue worker and infrastructure. The E1.73 On-demand exercise also needs the team’s release files listed in 5.2.6. If they are missing, follow the recorded run in 5.7 instead of attempting a cloud submission.

## 5.2.4 Confirm account and region {#part-5-2-4}

```sh
export AWS_REGION=ap-southeast-2
aws configure list
aws sts get-caller-identity --query Arn
```

**AWS only.** Verify that the CLI and console use the assigned development account and the Sydney Region. If the resources are missing, check the profile and Region first. Keep the account ID and role ARN out of shared screenshots.

**Prepare a run record.** Use a separate row for each environment. Keep account identifiers in your own notes and use short aliases in a shared report. Check the release before copying settings between workstations.

| Field | Local | AWS On-demand |
|---|---|---|
| Release | Git revision and bundle version | API package and ECS revision |
| Input | File size, dimensions and digest | Same digest plus the S3 version |
| Output | Original mask and correction history | Job status, archive and manifest |
| Completion | Export saved before closing | Result verified and task stop checked |

## 5.2.5 Review the Terraform configuration {#part-5-2-5}

Compare the root, integration and activation configurations separately. A deployed API does not tell you whether On-demand is enabled. Review the configuration here. The operator handles deployment.

1. Confirm Sydney (`ap-southeast-2`), the E1 environment and your assigned role. Distinguish Lambda permissions, ECS task execution permissions and the worker’s data access.
2. Compare the Terraform version with the project constraints and the provider version with the lock file. With the E1.73 package, check the three Lambda handlers against `services/research_v1/ondemand/package.py`.
3. Run these offline checks from the repository root. If packages or providers are missing, record the gap and continue with the configuration review.

```sh
.venv/bin/python -B infra/aws-e1/check_root.py
.venv/bin/python -B infra/aws-e1/activation/check.py
```

**Expected result:** configuration and mock plan checks finish without reading live AWS state. They do not authorize a job.

## 5.2.6 Start the Local dashboard {#part-5-2-6}

1. Open Terminal at the project root. Commit `27c7a0f` marks E1.72. E1.73 also requires `services/research_v1/ondemand/` and `frontend/e1-offline/cloud/demand.js`.
2. On the prepared Mac, check the Python environment and private model directory. A fresh clone omits model weights.
3. These commands are for Local. The last starts the legacy launcher and requires port 5173 to be free. If On-demand is already running, use its existing tab.

```sh
git rev-parse --short HEAD
.venv/bin/python --version
ls -d artifacts/docker-build-e1-rc5/bundle
.venv/bin/python -I -B frontend/e1-offline/dual/app.py --open
```

Keep the terminal open and select **Local** at [localhost:5173](http://localhost:5173/). If you don’t have the weights, use the prepared example in the offline demo. You can inspect its results but cannot run inference on a new image.

**E1.73 on a configured workstation.** Look for **AWS Cloud · On-demand** at localhost:5173. Its launcher uses `app.serve(demand=True)` with verified private configuration. HOLD indicates the legacy mode. The checks in 5.2.5 do not enable AWS.

![Local image selection screen](../../images/5-Workshop/local-dashboard.png)

## 5.2.7 Diagnose startup failures {#part-5-2-7}

| Symptom | First check |
|---|---|
| Import error | Run `.venv/bin/python -m pip check` and compare the supplied environment with the release. |
| Model missing | Verify the bundle path from the project root. Use the example if weights are unavailable. |
| Port busy | Reuse the prepared tab or close your previous local process. |
| Docker client only | Start Docker Desktop and verify the server section of `docker version`. |

**E1.72 background references**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [infra/aws-e1/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/README.md)
