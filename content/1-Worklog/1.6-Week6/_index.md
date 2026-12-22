---
title: "Week 6 Worklog"
date: 2026-11-23
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Period:** 23/11/2026 – 27/11/2026


### Week 6 Objectives:

- Understand container-based inference and asynchronous job processing.
- Study how AWS services coordinate an inference job without blocking the client.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Container images and ECR:** <br>&emsp; - Study container images and the role of ECR as an image repository | 23/11/2026 | 23/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Video 2](https://youtu.be/JIbIYCM48to) |
| 3 | **ECS Fargate and EC2:** <br>&emsp; - Compare ECS Fargate and EC2 deployment options for a CPU inference worker | 24/11/2026 | 24/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Video 3](https://youtu.be/OGYEXGy8ca4) |
| 4 | **SQS queue and retries:** <br>&emsp; - Study SQS message queues, visibility timeouts, retries and dead-letter queues | 25/11/2026 | 25/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Video 3](https://youtu.be/OGYEXGy8ca4) |
| 5 | **Asynchronous job workflow:** <br>&emsp; - Map the planned job flow from image upload and queue dispatch to ECS processing and S3 results | 26/11/2026 | 26/11/2026 | [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 6 | **Terraform and IAM boundaries:** <br>&emsp; - Review Terraform organization and IAM role separation for storage, queue and compute resources | 27/11/2026 | 27/11/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) <br> [Terraform course repository](https://github.com/sidpalas/devops-directive-terraform-course) |

### Week 6 Achievements:

- Understood the relationship between container registries, ECS tasks and CPU-based inference.
- Mapped the proposed asynchronous job lifecycle and failure-handling considerations.
- Established a foundation for interpreting the E0 integration in the following week.

### Learning video

**AWS Explained: The Most Important AWS Services To Know (Be A Better Dev)** — Compute, containers and application coordination.

{{< youtube OGYEXGy8ca4 >}}
