---
title: "Nhật ký công việc tuần 7"
date: 2026-11-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**Thời gian:** 30/11/2026 – 04/12/2026

### Mục tiêu tuần 7:

- Hiểu quy trình E0 từ đầu đến cuối đã được triển khai.
- Theo dõi vai trò của các dịch vụ xác thực, API, lưu trữ, hàng đợi và suy luận.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Rà soát tích hợp E0:** <br>&emsp; - Xem xét commit tích hợp E0 ngày 30/11 bao gồm mô hình, hạ tầng AWS và bản demo web | 30/11/2026 | 30/11/2026 | [Tích hợp AWS E0 và demo web](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 3 | **Xác thực và API:** <br>&emsp; - Tìm hiểu Cognito, API Gateway và Lambda <br>&emsp; - liên hệ với các yêu cầu tác vụ đã xác thực | 01/12/2026 | 01/12/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Video 3](https://youtu.be/OGYEXGy8ca4) <br> [Tích hợp AWS E0 và demo web](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 4 | **Tải lên S3 và xác minh:** <br>&emsp; - Xem xét quy trình tải ảnh lên S3 bằng URL ký trước, xác minh checksum và theo dõi trạng thái tác vụ | 02/12/2026 | 02/12/2026 | [Tích hợp AWS E0 và demo web](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 5 | **Hàng đợi, worker và kết quả:** <br>&emsp; - Theo dõi quá trình xử lý qua dispatcher, SQS, ECS Fargate và bảy tệp kết quả E0 | 03/12/2026 | 03/12/2026 | [Tích hợp AWS E0 và demo web](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 6 | **Hiển thị trình duyệt và độ trễ:** <br>&emsp; - Xem xét cách hiển thị kết quả trên trình duyệt <br>&emsp; - phân biệt độ trễ toàn quy trình với thời gian chạy mô hình khi đã khởi động | 04/12/2026 | 04/12/2026 | [Tích hợp AWS E0 và demo web](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) <br> [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Kết quả đạt được tuần 7:

- Nhóm đã tích hợp mô hình E0, hạ tầng AWS và bản demo trên trình duyệt trong commit ngày 30/11.
- Hiểu quy trình bất đồng bộ từ gửi yêu cầu đã xác thực đến truy xuất kết quả đã được kiểm chứng.
- Nhận thức rằng bảy tệp E0 và số liệu đo từng thành phần không đủ chứng minh thông lượng thực tế hoặc mức độ sẵn sàng triển khai E1.

### Video học tập

**AWS Explained: The Most Important AWS Services To Know (Be A Better Dev)** — Tích hợp API và dịch vụ điện toán.

{{< youtube OGYEXGy8ca4 >}}
