---
title: "Nhật ký công việc tuần 6"
date: 2026-11-23
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**Thời gian:** 23/11/2026 – 27/11/2026

### Mục tiêu tuần 6:

- Hiểu suy luận bằng container và xử lý tác vụ bất đồng bộ.
- Tìm hiểu cách các dịch vụ AWS phối hợp xử lý tác vụ suy luận mà không chặn ứng dụng khách.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Container image và ECR:** <br>&emsp; - Tìm hiểu container image và vai trò của ECR trong lưu trữ image | 23/11/2026 | 23/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Video 2](https://youtu.be/JIbIYCM48to) |
| 3 | **EC2 hay Fargate?:** <br>&emsp; - So sánh việc quản lý máy EC2 với việc chạy tác vụ suy luận bằng CPU trên ECS Fargate. Xác định nơi cấu hình CPU, bộ nhớ và kết nối mạng của từng phương án. | 24/11/2026 | 24/11/2026 | [Video EC2](https://youtu.be/eaicwmnSdCs) <br> [Điện toán ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_types.html) |
| 4 | **Hàng đợi SQS và cơ chế thử lại:** <br>&emsp; - Tìm hiểu hàng đợi SQS, visibility timeout, cơ chế thử lại và dead-letter queue | 25/11/2026 | 25/11/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Video 3](https://youtu.be/OGYEXGy8ca4) |
| 5 | **Luồng tác vụ bất đồng bộ:** <br>&emsp; - Mô tả luồng tác vụ dự kiến từ tải ảnh lên, chuyển tác vụ vào hàng đợi đến xử lý trên ECS và lưu kết quả vào S3 | 26/11/2026 | 26/11/2026 | [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 6 | **Terraform và phạm vi IAM:** <br>&emsp; - Ôn tập tổ chức cấu hình Terraform và phân tách vai trò IAM cho tài nguyên lưu trữ, hàng đợi và điện toán | 27/11/2026 | 27/11/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) <br> [Kho mã nguồn khóa học Terraform](https://github.com/sidpalas/devops-directive-terraform-course) |

### Kết quả đạt được tuần 6:

- Tôi phân biệt được trách nhiệm quản lý máy chủ khi dùng EC2 và Fargate, đồng thời mô tả được cách tác vụ ECS sử dụng image từ ECR.
- Mô tả vòng đời tác vụ bất đồng bộ dự kiến và các vấn đề cần xem xét khi xử lý lỗi.
- Có nền tảng để phân tích cột mốc tích hợp E0 trong tuần tiếp theo.

### Video học tập

**AWS Explained: The Most Important AWS Services To Know (Be A Better Dev)** — Điện toán, container và phối hợp ứng dụng.

{{< youtube OGYEXGy8ca4 >}}
