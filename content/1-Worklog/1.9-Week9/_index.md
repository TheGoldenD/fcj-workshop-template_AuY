---
title: "Week 9 Worklog"
date: 2026-12-14
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Period:** 14/12/2026 – 18/12/2026


### Week 9 Objectives:

- Examine isolated E1 resources and the least-privilege security model.
- Understand reproducible packaging and automated deployment validation.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **RC6 security remediation:** <br>&emsp; - Review the RC6 security remediation committed on 14 December <br>&emsp; - examine the remaining deployment gates | 14/12/2026 | 14/12/2026 | [RC6 security remediation](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/e70edbebae9dd11bf08c8b34b3b0edea05c83848) |
| 3 | **Isolation and resource protection:** <br>&emsp; - Study environment isolation, resource protection and scoped IAM permissions | 15/12/2026 | 15/12/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) <br> [Video 1](https://youtu.be/7HKot-brXFE) |
| 4 | **DynamoDB review infrastructure:** <br>&emsp; - Review the E1 DynamoDB review infrastructure committed on 16 December | 16/12/2026 | 16/12/2026 | [E1 review infrastructure](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/9792f94d632f4a6e2c1c22c4c7f77d8c63eae7bf) |
| 5 | **AWS isolation and security CI:** <br>&emsp; - Review the 17 December isolated AWS resources, backend hardening and Lambda packaging/security CI commits | 17/12/2026 | 17/12/2026 | [E1 isolated AWS resources and backend](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/876c02ae9c8be1fd4168db3d7af66fe5e917dca4) <br> [E1 Lambda packaging and security CI](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/375e0fa7fc2147201a22c3ac693ea35934b98a05) |
| 6 | **Validation and remaining work:** <br>&emsp; - Summarize reported infrastructure checks and local package tests <br>&emsp; - identify outstanding cloud runtime and frontend integration work | 18/12/2026 | 18/12/2026 | [E1 isolated AWS resources and backend](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/876c02ae9c8be1fd4168db3d7af66fe5e917dca4) <br> [E1 Lambda packaging and security CI](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/375e0fa7fc2147201a22c3ac693ea35934b98a05) |

### Week 9 Achievements:

- The team documented isolated E1 DynamoDB, S3, SQS and IAM resources, including infrastructure and runtime diagnostics.
- Reviewed reproducible Python Lambda packaging and ARM64 security regression CI evidence.
- Distinguished deployed supporting resources from the still-unapproved E1 worker and complete cloud integration.

### Learning video

**Complete Terraform Course — From Beginner to Pro (DevOps Directive)** — Multiple environments, testing and CI/CD.

{{< youtube 7xngnjfIlK4 >}}
