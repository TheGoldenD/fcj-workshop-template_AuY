---
title: "Nhật ký công việc tuần 8"
date: 2026-12-07
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**Thời gian:** 07/12/2026 – 11/12/2026

### Mục tiêu tuần 8:

- So sánh bản demo E0 chạy cục bộ với phương án lưu giao diện trên S3 và phân phối qua CloudFront.
- Xác định những tệp trình duyệt cần tải và những tệp phải giữ riêng tư.

### Công việc cần thực hiện trong tuần:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Tệp giao diện:** <br>&emsp; - Xem bản demo cục bộ, lập danh sách tệp HTML, JavaScript và CSS cần tải lên S3. Loại trừ thông tin xác thực, trọng số mô hình và kết quả tác vụ. | 07/12/2026 | 07/12/2026 | [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) <br> [Lưu trữ web trên S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html) |
| 3 | **Nguồn S3 riêng tư:** <br>&emsp; - So sánh website endpoint với bucket S3 thông thường dùng làm nguồn cho CloudFront. Xác định phương án hỗ trợ Origin Access Control (OAC). | 08/12/2026 | 08/12/2026 | [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| 4 | **Định tuyến yêu cầu:** <br>&emsp; - Vẽ đường đi của yêu cầu tải tệp JavaScript và yêu cầu tạo tác vụ đã xác thực. Phân biệt nơi xử lý từng yêu cầu. | 09/12/2026 | 09/12/2026 | [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 5 | **Quyền xem kết quả:** <br>&emsp; - Đối chiếu 7 tệp E0 với 13 tệp E1. Xác định kết quả mà giao diện E0 hiển thị được và lý do không lưu chúng trong bucket chứa trang web. | 10/12/2026 | 10/12/2026 | [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 6 | **Kế hoạch kiểm tra CloudFront:** <br>&emsp; - Ghi kết quả mong đợi cho ba phép thử: tải trang qua CloudFront, từ chối truy cập ẩn danh trực tiếp vào S3 và yêu cầu đăng nhập khi gọi API tác vụ. | 11/12/2026 | 11/12/2026 | [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) <br> [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Kết quả đạt được tuần 8:

- Tôi phân biệt được tệp giao diện có thể công khai với ảnh đầu vào, tệp mô hình và kết quả cần giữ riêng tư.
- Tôi giải thích được vì sao bucket nguồn vẫn có thể giữ riêng tư khi CloudFront phân phối trang web.
- Tôi lập danh sách kiểm tra cho phương án lưu trữ web dự kiến và dùng bản demo E0 cục bộ làm căn cứ đối chiếu.

### Đọc thêm

- [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Lưu trữ web trên S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html)
