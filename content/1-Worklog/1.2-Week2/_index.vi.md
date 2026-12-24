---
title: "Nhật ký công việc tuần 2"
date: 2026-10-26
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Thời gian:** 26/10/2026 – 30/10/2026

### Mục tiêu tuần 2:

- Xác định các thông số cần chuẩn bị cho máy chủ EC2 trong bài thực hành.
- Phân biệt kết nối mạng với quyền đọc đối tượng S3 của ứng dụng.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Cấu hình khởi tạo EC2:** <br>&emsp; - Theo dõi ví dụ EC2 và liệt kê AMI, loại máy và dung lượng ổ đĩa cho bài thực hành nhỏ. | 26/10/2026 | 26/10/2026 | [Video EC2](https://youtu.be/eaicwmnSdCs) <br> [Bài thực hành EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) |
| 3 | **Region và subnet:** <br>&emsp; - Tìm các mục Region, Availability Zone và subnet trong màn hình tạo EC2. Vẽ vị trí của máy trong VPC. | 27/10/2026 | 27/10/2026 | [Bài thực hành EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) <br> [VPC cơ bản](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html) |
| 4 | **Vai trò IAM cho EC2:** <br>&emsp; - Xác định quyền cần cấp cho máy EC2 để đọc ảnh mẫu mà không phải lưu khóa truy cập trên máy. | 28/10/2026 | 28/10/2026 | [Vai trò IAM cho EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) |
| 5 | **Nhóm bảo mật:** <br>&emsp; - So sánh quy tắc cho phép máy khách được duyệt kết nối vào với quy tắc cho phép EC2 gửi yêu cầu HTTPS đến S3. | 29/10/2026 | 29/10/2026 | [Nhóm bảo mật](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html) <br> [Video EC2](https://youtu.be/eaicwmnSdCs) |
| 6 | **Chi phí và dọn dẹp tài nguyên:** <br>&emsp; - Phân biệt thao tác dừng và chấm dứt máy EC2. Liệt kê các ổ đĩa và địa chỉ IP công cộng cần kiểm tra sau đó. | 30/10/2026 | 30/10/2026 | [Bài thực hành EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html) <br> [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |

### Kết quả đạt được tuần 2:

- Tôi phân biệt được việc cho phép lưu lượng HTTPS với việc cấp quyền đọc đối tượng riêng tư trên S3.
- Tôi xác định được các thông số máy chủ, lưu trữ và mạng cần kiểm tra trước và sau bài thực hành EC2.

### Video học tập

**AWS Certified Cloud Practitioner Certification Course 2026 (freeCodeCamp.org)** — Hạ tầng toàn cầu, danh tính, mạng và trách nhiệm.

{{< youtube 7HKot-brXFE >}}

**Amazon EC2** — Cấu hình, truy cập và dọn dẹp máy chủ EC2.

{{< youtube eaicwmnSdCs >}}
