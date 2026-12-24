---
title: "Nhật ký công việc tuần 10"
date: 2026-12-21
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Thời gian:** 21/12/2026 – 25/12/2026

**Trạng thái:** Tuần hiện tại — công việc và kết quả dự kiến, chưa xác nhận hoàn thành.

### Mục tiêu tuần 10:

- Chuẩn bị phép thử có thể lặp lại với một ảnh và nêu tiêu chí xác nhận kết quả.
- Ước tính chi phí thực hành và ghi rõ ai có quyền dọn dẹp từng tài nguyên.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Kiến trúc workshop:** <br>&emsp; - Tách ví dụ backend EC2 và phân phối web qua CloudFront khỏi API tác vụ và worker Fargate của E0. Không đưa việc kích hoạt E1 trên AWS vào bài thực hành. | 21/12/2026 | Dự kiến: 21/12/2026 | [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) <br> [Điện toán ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/launch_types.html) |
| 3 | **Định giá AWS và thời gian tác vụ:** <br>&emsp; - Ôn tập cách tính giá, quản lý ngân sách AWS và phân biệt thời gian suy luận với thời gian tồn tại tác vụ được tính phí | 22/12/2026 | Dự kiến: 22/12/2026 | [Video 1](https://youtu.be/7HKot-brXFE) <br> [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 4 | **Kiểm thử với một ảnh:** <br>&emsp; - Viết kịch bản đăng nhập, tải ảnh, theo dõi tác vụ và nhận 7 tệp E0. Bổ sung trường hợp ảnh tải lên bị từ chối. | 23/12/2026 | Dự kiến: 23/12/2026 | [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 5 | **Danh sách dọn dẹp:** <br>&emsp; - Tách tài nguyên tạm của bài thực hành khỏi tài nguyên dùng chung. Liệt kê tác vụ, dữ liệu lưu trữ, nhật ký và chi phí mà người phụ trách cần kiểm tra sau buổi thực hành. | 24/12/2026 | Dự kiến: 24/12/2026 | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) <br> [Terraform dự án](https://github.com/LUONGDUCTHINH/marstriage-ai/tree/main/infra/aws) |
| 6 | **Rà soát minh chứng:** <br>&emsp; - Đối chiếu từng bước workshop với sơ đồ, kết quả kiểm thử hoặc ảnh chụp đã che thông tin nhạy cảm. Liệt kê minh chứng còn thiếu và các bước chưa xác minh. | 25/12/2026 | Dự kiến: 25/12/2026 | [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Kết quả đạt được tuần 10 (dự kiến):

- Danh sách kiểm thử cho giao diện, API tác vụ và 7 tệp kết quả E0.
- Bản ước tính chi phí phân biệt thời gian chạy worker với thời gian suy luận của mô hình.
- Danh sách dọn dẹp nêu rõ tài nguyên dùng chung cần giữ lại và minh chứng còn thiếu.

### Video học tập

**AWS Certified Cloud Practitioner Certification Course 2026 (freeCodeCamp.org)** — Thanh toán, định giá và ôn tập Well-Architected.

{{< youtube 7HKot-brXFE >}}
