---
title: "Nhật ký công việc tuần 9"
date: 2026-12-14
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

**Thời gian:** 14/12/2026 – 18/12/2026

### Mục tiêu tuần 9:

- Khảo sát các tài nguyên E1 được tách biệt và mô hình bảo mật theo nguyên tắc cấp quyền tối thiểu.
- Hiểu việc đóng gói có khả năng tái lập và kiểm chứng triển khai tự động.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Khắc phục bảo mật RC6:** <br>&emsp; - Xem xét commit khắc phục bảo mật RC6 ngày 14/12 <br>&emsp; - phân tích các điều kiện cần đáp ứng trước khi triển khai | 14/12/2026 | 14/12/2026 | [Khắc phục bảo mật RC6](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/e70edbebae9dd11bf08c8b34b3b0edea05c83848) |
| 3 | **Cô lập và bảo vệ tài nguyên:** <br>&emsp; - Tìm hiểu cách cô lập môi trường, bảo vệ tài nguyên và giới hạn phạm vi cấp quyền IAM | 15/12/2026 | 15/12/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) <br> [Video 1](https://youtu.be/7HKot-brXFE) |
| 4 | **Hạ tầng đánh giá DynamoDB:** <br>&emsp; - Xem xét hạ tầng DynamoDB phục vụ đánh giá E1 trong commit ngày 16/12 | 16/12/2026 | 16/12/2026 | [Hạ tầng đánh giá E1](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/9792f94d632f4a6e2c1c22c4c7f77d8c63eae7bf) |
| 5 | **Cô lập AWS và CI bảo mật:** <br>&emsp; - Xem xét các commit ngày 17/12 về tài nguyên AWS tách biệt, tăng cường bảo mật backend, đóng gói Lambda và CI bảo mật | 17/12/2026 | 17/12/2026 | [Tài nguyên AWS tách biệt và backend E1](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/876c02ae9c8be1fd4168db3d7af66fe5e917dca4) <br> [Đóng gói Lambda và CI bảo mật E1](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/375e0fa7fc2147201a22c3ac693ea35934b98a05) |
| 6 | **Kiểm chứng và công việc còn lại:** <br>&emsp; - Tổng hợp các kiểm tra hạ tầng và kiểm thử gói cục bộ đã được báo cáo <br>&emsp; - xác định công việc còn lại liên quan đến môi trường chạy đám mây và tích hợp frontend | 18/12/2026 | 18/12/2026 | [Tài nguyên AWS tách biệt và backend E1](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/876c02ae9c8be1fd4168db3d7af66fe5e917dca4) <br> [Đóng gói Lambda và CI bảo mật E1](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/375e0fa7fc2147201a22c3ac693ea35934b98a05) |

### Kết quả đạt được tuần 9:

- Nhóm đã ghi nhận các tài nguyên DynamoDB, S3, SQS và IAM tách biệt dành cho E1, cùng kết quả chẩn đoán hạ tầng và môi trường chạy.
- Đã xem xét minh chứng đóng gói Python Lambda có khả năng tái lập và CI kiểm thử hồi quy bảo mật ARM64.
- Phân biệt các tài nguyên hỗ trợ đã được triển khai với worker E1 chưa được phê duyệt và việc tích hợp đám mây hoàn chỉnh.

### Video học tập

**Complete Terraform Course — From Beginner to Pro (DevOps Directive)** — Nhiều môi trường, kiểm thử và CI/CD.

{{< youtube 7xngnjfIlK4 >}}
