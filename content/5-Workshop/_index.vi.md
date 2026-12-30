---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Tổng quan

**MarsTriage AI** nhận diện đất, đá gốc, cát và đá lớn trong ảnh do xe tự hành chụp trên Sao Hỏa. Dự án tích hợp chức năng dự đoán và đánh giá vào cùng một giao diện. Người đánh giá có thể đối chiếu mặt nạ địa hình với ảnh gốc và nhận ra những vùng mà mô hình khó phân biệt giữa các lớp.

[Môi trường AWS](5.1-introduction/#part-5-1-1) xử lý ảnh theo yêu cầu tại Sydney. Phiên bản Local hỗ trợ chạy mô hình trên CPU và chỉnh sửa nhãn. Bản minh họa ngoại tuyến hiển thị kết quả có sẵn mà không xử lý ảnh mới.

Môi trường E1.73 cho phép chạy một tác vụ tại một thời điểm và dùng chung hạn mức mười lượt tiếp nhận mỗi ngày. Hạn mức được đặt lại lúc nửa đêm theo giờ Việt Nam (UTC+7). Mỗi công việc được tiếp nhận đều tính một lượt, kể cả khi mô hình gặp lỗi sau đó.

**Kết quả chính.** Lần chạy E1.73 ngày 30/12/2026 trả về đủ 13 tệp và tất cả mã băm đều khớp. Kết quả này xác nhận tính toàn vẹn của bộ tệp. Dữ liệu hiện có chưa đủ để xác định độ chính xác của từng đường biên, tổng thời gian người dùng chờ hay chi phí của một lần chạy.

## Nội dung

| Phần | Nội dung báo cáo |
|---|---|
| [5.1 · Giới thiệu](5.1-introduction/) | Môi trường AWS và phân vùng địa hình |
| [5.2 · Môi trường và các thành phần phụ thuộc](5.2-environment-and-resource-preparation/) | Phiên bản mã nguồn, thành phần phụ thuộc và giao diện Local |
| [5.3 · Xác thực và quản lý công việc](5.3-lambda-api-gateway/) | Xác thực, yêu cầu API và hạn mức tiếp nhận |
| [5.4 · Lưu trữ ảnh và chuyển giao công việc với Amazon S3 và Amazon SQS](5.4-s3-sqs/) | Phiên bản ảnh, cơ chế thử lại và bản kê khai kết quả |
| [5.5 · Phân tích ảnh bằng Amazon ECS và AWS Fargate](5.5-ecs-fargate/) | Ảnh container, quá trình dự đoán và vòng đời tác vụ |
| [5.6 · Giám sát bằng Amazon CloudWatch](5.6-configure-cloudwatch/) | Nhật ký, các khoảng thời gian đo được và đề xuất cảnh báo |
| [5.7 · Kiểm thử tích hợp và đánh giá kết quả](5.7-system-integration-and-testing/) | Bằng chứng kiểm thử, dự đoán và tính toàn vẹn của tệp nén |
| [5.8 · Mức sử dụng tài nguyên và quản lý chi phí](5.8-cleanup-and-cost-management/) | Tài nguyên tính toán, phạm vi tính phí và tài nguyên còn lưu |
