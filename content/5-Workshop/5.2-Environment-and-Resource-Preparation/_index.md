---
title: "Project environment and dependencies"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

The public source and the deployed release covered different parts of the project. E1.72 documented the local dashboard, worker and infrastructure. The cloud results in this report came from E1.73, which also included the On-demand API and browser client.

[Tools](#part-5-2-1) · [AWS configuration](#part-5-2-2) · [Dashboard](#part-5-2-3)

## 5.2.1 Source revision and runtime dependencies {#part-5-2-1}

Git identified the source revision. Local inference also depended on a Python environment and private model weights, neither of which came with a fresh checkout. Docker was a build dependency for the ARM64 worker, not a requirement for viewing saved results.

**Reference commands: tool versions and E1.72 source (`27c7a0f`).**

```sh
git --version
python3 --version
docker version
terraform version
aws --version
```

```sh
git clone https://github.com/LUONGDUCTHINH/marstriage-ai.git
cd marstriage-ai
git checkout --detach 27c7a0f6c24e2690e6841b7ed3190295dad67736
git rev-parse --short HEAD
ls services/research_v1 frontend/e1-offline infra/aws-e1
```

The two modes use different records to identify a run. The input checksum is the common point of comparison, since a file name alone cannot identify the image bytes.

| Field | Local | AWS On-demand |
|---|---|---|
| Release | Git revision and bundle version | API package and ECS revision |
| Input | File size, dimensions and digest | Same digest plus the S3 version |
| Output | Original mask and correction history | Job status, archive and manifest |
| Completion | Export saved before closing | Result verified and task stop checked |

## 5.2.2 AWS account and Terraform configuration {#part-5-2-2}

The AWS configuration targets the development account in Sydney. The account and Region determine which resources appear in a read-only review. The following AWS CLI example identifies that context without changing resources.

```sh
export AWS_REGION=ap-southeast-2
aws configure list
aws sts get-caller-identity --query Arn
```

The Terraform root defines the infrastructure. The integration and activation configurations connect the components and control whether On-demand accepts work. An API endpoint can therefore exist while submissions remain disabled. The project constrains the Terraform version and records provider versions in its lock file.

The offline checks below cover the root and activation configuration. They do not deploy the services or establish that a live request succeeded.

```sh
.venv/bin/python -B infra/aws-e1/check_root.py
.venv/bin/python -B infra/aws-e1/activation/check.py
```

## 5.2.3 Dashboard modes and limitations {#part-5-2-3}

On the development workstation, the legacy launcher served the [dashboard](http://localhost:5173/) on port 5173. **Local** used the CPU and the private model bundle. The offline demo displayed an existing prediction without running the model on a new image.

**Local launcher and environment references.**

```sh
git rev-parse --short HEAD
.venv/bin/python --version
ls -d artifacts/docker-build-e1-rc5/bundle
.venv/bin/python -I -B frontend/e1-offline/dual/app.py --open
```

The E1.73 launcher used `app.serve(demand=True)` with private configuration, `services/research_v1/ondemand/` and `frontend/e1-offline/cloud/demand.js`. The label **AWS Cloud · On-demand** distinguished this mode from the legacy **HOLD** screen.

![Local dashboard with a file picker and a drop area](../../images/5-Workshop/local-dashboard.png)

*Figure 5.2.1. The Local dashboard supports file selection and drag-and-drop uploads from the workstation.*

Missing dependencies prevent Python imports, while missing weights prevent inference. A process already using the dashboard port prevents a second launcher from binding to it. A Docker client without a running engine affects the container build only.

**E1.72 background references**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [infra/aws-e1/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/README.md)
