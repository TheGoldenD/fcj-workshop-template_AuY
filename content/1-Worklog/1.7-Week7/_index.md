---
title: "Week 7 Worklog"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Period:** 30/11/2026 – 04/12/2026


### Week 7 Objectives:

- Understand the implemented E0 end-to-end workflow.
- Trace the roles of authentication, API, storage, queue and inference services.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **E0 integration review:** <br>&emsp; - Review the 30 November E0 integration commit covering models, AWS infrastructure and the web demo | 30/11/2026 | 30/11/2026 | [E0 AWS and web demo integration](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 3 | **Authentication and API:** <br>&emsp; - Study Cognito identity, API Gateway and Lambda <br>&emsp; - relate these services to authenticated job requests | 01/12/2026 | 01/12/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Video 3](https://youtu.be/OGYEXGy8ca4) <br> [E0 AWS and web demo integration](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 4 | **S3 upload and verification:** <br>&emsp; - Review presigned S3 upload, checksum verification and job state tracking | 02/12/2026 | 02/12/2026 | [E0 AWS and web demo integration](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 5 | **Queue, worker and results:** <br>&emsp; - Trace dispatcher, SQS and ECS Fargate processing and the seven E0 result artifacts | 03/12/2026 | 03/12/2026 | [E0 AWS and web demo integration](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 6 | **Browser display and latency:** <br>&emsp; - Review the browser result display and distinguish end-to-end latency from warm model execution time | 04/12/2026 | 04/12/2026 | [E0 AWS and web demo integration](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Week 7 Achievements:

- The team integrated the earlier E0 model, AWS infrastructure and browser demo in the 30 November commit.
- Understood the asynchronous workflow from authenticated submission to verified result retrieval.
- Recognized that the seven E0 files and component benchmarks do not establish production throughput or E1 deployment readiness.

### Learning video

**AWS Explained: The Most Important AWS Services To Know (Be A Better Dev)** — API and compute service integration.

{{< youtube OGYEXGy8ca4 >}}
