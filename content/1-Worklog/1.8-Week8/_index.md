---
title: "Week 8 Worklog"
date: 2026-12-07
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Period:** 07/12/2026 – 11/12/2026


### Week 8 Objectives:

- Compare the local E0 demo with a frontend hosted on S3 and delivered through CloudFront.
- Identify which files the browser needs and which must stay private.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Frontend files:** <br>&emsp; - Inspect the local demo and list the HTML, JavaScript and stylesheets needed for an S3 upload. Exclude credentials, model weights and job results. | 07/12/2026 | 07/12/2026 | [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) <br> [S3 hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html) |
| 3 | **Private S3 origin:** <br>&emsp; - Compare an S3 website endpoint with a regular S3 bucket origin. Identify which one supports CloudFront Origin Access Control (OAC). | 08/12/2026 | 08/12/2026 | [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| 4 | **Request routing:** <br>&emsp; - Sketch where the browser sends a request for a JavaScript file and where it sends an authenticated job request. Keep the two paths separate. | 09/12/2026 | 09/12/2026 | [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 5 | **Result visibility:** <br>&emsp; - Compare the seven E0 files with the thirteen E1 files. Identify which results the E0 browser can display and why they do not belong in the static site bucket. | 10/12/2026 | 10/12/2026 | [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 6 | **CloudFront test plan:** <br>&emsp; - Write expected results for three checks: the page loads through CloudFront, anonymous S3 access is denied and the job API requires sign-in. | 11/12/2026 | 11/12/2026 | [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Week 8 Achievements:

- I separated public site files from private inputs, model files and predictions.
- I could explain why the source bucket can remain private when CloudFront serves the site.
- I outlined checks for the proposed hosting setup. The local E0 demo remains the reference for browser behavior.

### Further reading

- [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [S3 hosting](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
