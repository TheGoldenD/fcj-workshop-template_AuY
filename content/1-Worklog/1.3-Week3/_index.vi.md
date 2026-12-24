---
title: "Nhật ký công việc tuần 3"
date: 2026-11-02
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Thời gian:** 02/11/2026 – 06/11/2026

### Mục tiêu tuần 3:

- Mô tả cách EC2 truy cập S3 từ VPC và so sánh với đường truy cập từ mạng tại chỗ.
- Xác định các tài nguyên Terraform và chính sách truy cập cho từng đường kết nối.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Từ EC2 đến S3:** <br>&emsp; - Vẽ đường đi từ subnet của EC2 đến S3 qua gateway endpoint. Xác định bảng định tuyến gắn với subnet đó. | 02/11/2026 | 02/11/2026 | [Gateway endpoint cho S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) <br> [Video EC2](https://youtu.be/eaicwmnSdCs) |
| 3 | **Interface endpoint cho S3:** <br>&emsp; - So sánh đường đi qua gateway endpoint với đường từ máy tại chỗ qua VPN, DNS riêng và interface endpoint. | 03/11/2026 | 03/11/2026 | [S3 PrivateLink](https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html) |
| 4 | **Kiểm tra quyền truy cập S3:** <br>&emsp; - Soạn hai tình huống: đọc tệp mẫu được phép và yêu cầu tệp ngoài tiền tố cho phép. Đối chiếu chính sách IAM, endpoint và bucket cho từng trường hợp. | 04/11/2026 | 04/11/2026 | [Chính sách endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-access.html) <br> [Gateway endpoint cho S3](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints-s3.html) |
| 5 | **Kiến thức cơ bản Terraform:** <br>&emsp; - Tìm hiểu khái niệm Terraform, provider, resource và cấu hình HCL | 05/11/2026 | 05/11/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) <br> [Kho mã nguồn khóa học Terraform](https://github.com/sidpalas/devops-directive-terraform-course) |
| 6 | **Đọc kế hoạch Terraform:** <br>&emsp; - Xác định các thay đổi dự kiến về bảng định tuyến, endpoint và chính sách trong kế hoạch Terraform. Phân biệt kiểm tra cục bộ với thay đổi tài nguyên AWS. | 06/11/2026 | 06/11/2026 | [Video 4](https://youtu.be/7xngnjfIlK4) <br> [Kho mã nguồn khóa học Terraform](https://github.com/sidpalas/devops-directive-terraform-course) |

### Kết quả đạt được tuần 3:

- Tôi giải thích được vì sao máy trong VPC có thể dùng gateway endpoint còn máy tại chỗ không thể dùng trực tiếp endpoint này.
- Tôi biết cách kiểm tra riêng đường mạng và quyền truy cập khi không đọc được tệp từ S3.
- Tôi phân biệt được bước kiểm tra cấu hình Terraform với bước triển khai.

### Video học tập

**Complete Terraform Course — From Beginner to Pro (DevOps Directive)** — Giới thiệu, thiết lập và kiến thức cơ bản về Terraform.

{{< youtube 7xngnjfIlK4 >}}
