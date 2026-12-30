---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Tổng quan

Hãy bắt đầu từ [tổng quan môi trường AWS](5.1-introduction/#part-5-1-1) rồi theo dõi cách **MarsTriage AI** tạo mặt nạ từ một ảnh địa hình sao Hỏa. Bạn sẽ dùng cùng một mã tác vụ để xác định phiên bản ảnh đầu vào, kiểm tra kết quả và xác nhận thời điểm tác vụ dừng.

- **Local:** Nếu máy đã có trọng số mô hình, hãy chạy thử trên CPU theo [mục 5.2](5.2-environment-and-resource-preparation/) rồi xuất bản hiệu chỉnh theo [mục 5.7](5.7-system-integration-and-testing/). Bạn không cần tài khoản AWS.
- **Mã nguồn hoặc bản demo ngoại tuyến:** Đối chiếu cấu hình với ảnh chụp và kết quả đã lưu. Bản demo chỉ hiển thị ví dụ có sẵn, không chạy dự đoán mới.
- **AWS On-demand:** Nếu người vận hành đã bật E1.73, hãy đăng nhập trên giao diện đã cấu hình. Gửi một ảnh ở [mục 5.7](5.7-system-integration-and-testing/) và dùng cùng một mã tác vụ trong suốt bài thực hành.

**Trước khi gửi ảnh:** Môi trường E1.73 chỉ chạy một tác vụ tại một thời điểm. Cả nhóm dùng chung 10 lượt mỗi ngày, tính lại từ 00:00 giờ Việt Nam (UTC+7). Khi API đã chấp nhận ảnh tải lên, hệ thống vẫn tính lượt dù bước suy luận sau đó thất bại.

**Dữ liệu mẫu:** Mục 5.7 dùng bộ kết quả E1.73 đã lưu tại Sydney. Các ví dụ từ phiên E1.72 có ghi chú riêng. Bạn có thể rà soát kết quả mà không cần gửi thêm ảnh.

## Nội dung

| Mục | Nội dung thực hành |
|---|---|
| [5.1 · Giới thiệu](5.1-introduction/) | Tìm hiểu môi trường AWS và theo dõi ảnh từ lúc đăng nhập đến khi có mặt nạ địa hình. |
| [5.2 · Chuẩn bị](5.2-environment-and-resource-preparation/) | Chọn môi trường, kiểm tra công cụ và mở giao diện. |
| [5.3 · Lambda và API Gateway](5.3-lambda-api-gateway/) | Kiểm tra quyền gửi ảnh và đọc bản ghi tác vụ. |
| [5.4 · S3 và SQS](5.4-s3-sqs/) | Xác định phiên bản ảnh trên S3 và theo dõi mã tác vụ qua hàng đợi. |
| [5.5 · ECS và Fargate](5.5-ecs-fargate/) | Xác định worker và kiểm tra thời điểm tác vụ dừng. |
| [5.6 · CloudWatch](5.6-configure-cloudwatch/) | Dùng nhật ký và chỉ số để tìm nguyên nhân thiếu kết quả hoặc hệ thống báo bận. |
| [5.7 · Kiểm thử và rà soát](5.7-system-integration-and-testing/) | Rà soát dự đoán, xác minh bộ tệp và so sánh thời gian xử lý. |
| [5.8 · Dọn dẹp và chi phí](5.8-cleanup-and-cost-management/) | Kiểm tra chi phí, kết thúc phiên và ghi lại tài nguyên còn lưu. |
