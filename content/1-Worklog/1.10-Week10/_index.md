---
title: "Week 10 Worklog"
date: 2026-12-21
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Period:** 21/12/2026 – 25/12/2026

**Status:** Current week — planned activities and expected outcomes, not confirmed completed.

### Week 10 Objectives:

- Prepare a repeatable test for one image and specify what counts as a successful result.
- Estimate the cost of the exercise and document who can remove each resource.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Workshop architecture:** <br>&emsp; - Label the EC2 backend and CloudFront hosting examples separately from the E0 job API and Fargate worker. Keep E1 cloud activation outside the lab. | 21/12/2026 | Planned: 21/12/2026 | [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) <br> [ECS compute](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_types.html) |
| 3 | **AWS pricing and task lifetime:** <br>&emsp; - Review pricing, AWS budget awareness and the distinction between inference time and billable task lifetime | 22/12/2026 | Planned: 22/12/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 4 | **One-image test:** <br>&emsp; - Write a test case for sign-in, upload, job tracking and retrieval of seven E0 files. Include a second case for a rejected upload. | 23/12/2026 | Planned: 23/12/2026 | [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 5 | **Cleanup checklist:** <br>&emsp; - Separate disposable lab resources from shared resources. List the tasks, storage, logs and billing items an authorized operator should check after the exercise. | 24/12/2026 | Planned: 24/12/2026 | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) <br> [Project Terraform](https://github.com/LUONGDUCTHINH/marstriage-ai/tree/main/infra/aws) |
| 6 | **Final evidence review:** <br>&emsp; - Match each workshop step to a diagram, test result or redacted screenshot. List missing evidence and leave unverified steps open. | 25/12/2026 | Planned: 25/12/2026 | [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Week 10 Achievements (expected):

- A test checklist covering the browser, job API and seven E0 results.
- A cost estimate that distinguishes worker runtime from model inference time.
- A cleanup checklist that protects shared resources and records outstanding evidence.

### Learning video

**AWS Certified Cloud Practitioner Certification Course 2026 (freeCodeCamp.org)** — Billing, pricing and Well-Architected review.

{{< youtube 7HKot-brXFE >}}
