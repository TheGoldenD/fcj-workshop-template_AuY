---
title: "Week 10 Worklog"
date: 2026-12-21
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Period:** 21/12/2026 – 25/12/2026

This week, I worked on the MarsTriage AI proposal and workshop report. I focused on making sure the architecture diagram and the end-to-end workflow told the same story.

### Work completed

| Area | What I did |
| --- | --- |
| Proposal | I revised the AWS architecture and traced how a job moves from the browser to the inference worker. I showed the dispatcher sending the job ID to Amazon SQS and starting the Fargate task as two separate actions. |
| Workshop | I moved the AWS environment overview to the beginning of the introduction, combined related subsections and rewrote the instructions as a report on the project. |
| Diagrams and captions | I checked the diagrams against the surrounding text and placed the figure numbers and explanations below each image. |
| Hugo report | I organized the English and Vietnamese pages and prepared the workshop content and images for publication through GitHub Pages. |

### What I learned

The biggest improvement came from following one image through the system. That made it easier to explain why the browser sends the image to S3 while the queue carries only the job ID. It also helped me spot places where a diagram and its caption described different parts of the process.

### References

- [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai)
- [Workshop overview](../../5-workshop/)

### Learning video

**AWS Certified Cloud Practitioner Certification Course 2026 (freeCodeCamp.org)** — AWS pricing, billing and the Well-Architected Framework.

{{< youtube 7HKot-brXFE >}}
