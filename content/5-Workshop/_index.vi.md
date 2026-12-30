---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Tổng quan

Trong bài thực hành này, bạn sẽ dùng **MarsTriage AI** để rà soát một ảnh địa hình sao Hỏa. Hãy chọn một tảng đá có bóng đổ, xem mô hình đặt đường biên ở đâu rồi lần theo mã tác vụ để tìm đúng phiên bản ảnh mà worker đã đọc.

### Chọn cách thực hành

- **Local:** Nếu máy đã có trọng số mô hình, hãy chạy thử trên CPU theo [mục 5.2](5.2-environment-and-resource-preparation/) rồi xuất bản hiệu chỉnh theo [mục 5.7](5.7-system-integration-and-testing/). Bạn không cần tài khoản AWS.
- **Mã nguồn hoặc bản demo ngoại tuyến:** Đối chiếu cấu hình với ảnh chụp và kết quả đã lưu. Bản demo chỉ hiển thị ví dụ có sẵn, không chạy dự đoán mới.
- **AWS On-demand:** Nếu người vận hành đã bật E1.73, hãy đăng nhập trên giao diện đã cấu hình. Gửi một ảnh ở [mục 5.7](5.7-system-integration-and-testing/) và dùng cùng một mã tác vụ trong suốt bài thực hành.

**Trước khi gửi ảnh:** Môi trường E1.73 chỉ chạy một tác vụ tại một thời điểm. Cả nhóm dùng chung 10 lượt mỗi ngày, tính lại từ 00:00 giờ Việt Nam (UTC+7). Khi API đã chấp nhận ảnh tải lên, hệ thống vẫn tính lượt dù bước suy luận sau đó thất bại.

**Dữ liệu mẫu:** Mục 5.7 dùng bộ kết quả E1.73 đã lưu tại Sydney. Các ví dụ từ phiên E1.72 có ghi chú riêng. Bạn có thể rà soát kết quả mà không cần gửi thêm ảnh.

### Những điểm cần kiểm tra cho từng tác vụ

| Câu hỏi | Bắt đầu từ | Bằng chứng cần giữ |
|---|---|---|
| Ai được phép gửi ảnh? | [5.3 · Xác thực và tiếp nhận](5.3-lambda-api-gateway/#part-5-3-2) | Phản hồi API và bí danh tác vụ |
| Worker xử lý phiên bản ảnh nào? | [5.4 · Tải ảnh qua URL ký sẵn](5.4-s3-sqs/#part-5-4-2) | Phiên bản S3 và mã băm |
| Khi nào tài nguyên tính toán dừng? | [5.5 · Vòng đời tác vụ](5.5-ecs-fargate/#part-5-5-9) | Bản ghi dừng đúng tác vụ ECS |
| Kiểm tra kết quả bằng cách nào? | [5.7 · Ca kiểm thử](5.7-system-integration-and-testing/#part-5-7-6) | Bộ tệp đã xác minh và ghi chú rà soát |

## Nội dung

1. [Giới thiệu](5.1-introduction/)
2. [Chuẩn bị môi trường và tài nguyên](5.2-environment-and-resource-preparation/)
3. [Triển khai backend với AWS Lambda và API Gateway](5.3-lambda-api-gateway/)
4. [Cấu hình Amazon S3 và Amazon SQS](5.4-s3-sqs/)
5. [Triển khai mô hình AI với Amazon ECS và AWS Fargate](5.5-ecs-fargate/)
6. [Cấu hình giám sát bằng Amazon CloudWatch](5.6-configure-cloudwatch/)
7. [Tích hợp và kiểm thử hệ thống](5.7-system-integration-and-testing/)
8. [Dọn dẹp và quản lý chi phí](5.8-cleanup-and-cost-management/)
