---
title: "Mức sử dụng tài nguyên và quản lý chi phí"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

Dự án chỉ chạy mô hình khi có ảnh cần xử lý. Việc lưu trữ, ghi nhật ký và kiểm tra theo lịch vẫn có thể tiếp diễn giữa các lần chạy. Các ảnh chụp tài khoản hiện có chưa tách được chi phí cho một lần dự đoán của MarsTriage AI.

[Ước tính](#part-5-8-1) · [Hóa đơn](#part-5-8-2) · [Trạng thái tài nguyên](#part-5-8-3)

## 5.8.1 Tài nguyên tính toán và chi phí duy trì {#part-5-8-1}

Định nghĩa tác vụ cấp 2 vCPU và 4 GiB bộ nhớ. Với **giả định 90 giây tính phí**, tác vụ sẽ dùng 0,05 vCPU-giờ và 0,10 GiB-giờ. Thời lượng này chỉ là giả định, không phải khoảng thời gian gần sáu giây trong nhật ký xử lý. [AWS Pricing Calculator](https://calculator.aws/) hỗ trợ ước tính theo đơn giá Linux/ARM64 tại Sydney.

| Dịch vụ | Cơ sở phân bổ chi phí |
|---|---|
| Fargate | Thời gian tính phí nhân với lượng CPU và bộ nhớ được cấp. |
| Lambda | Số yêu cầu và thời lượng theo bộ nhớ của từng hàm, kể cả những lần gọi theo lịch. |
| S3 và ECR | Các phiên bản đối tượng, ảnh container còn lưu và yêu cầu có tính phí. |
| API Gateway, SQS và DynamoDB | Lượt gọi API kể cả truy vấn trạng thái, thao tác hàng đợi và lượt đọc ghi dữ liệu. |
| CloudWatch và mạng | Lượng nhật ký tiếp nhận, thời gian lưu, truyền dữ liệu và tài nguyên mạng đã cấp. |

## 5.8.2 Số liệu từ Cost Explorer và AWS Budgets {#part-5-8-2}

Ảnh chụp Cost Explorer bao quát giai đoạn từ 30/11 đến 30/12/2026. Chế độ xem gộp nhiều dịch vụ và áp dụng bốn bộ lọc. Để ước tính riêng cho dự án, hai báo cáo cần thống nhất kỳ tính phí, khu vực Sydney, thẻ dự án và cách tính các khoản tín dụng. Dịch vụ dùng chung hoặc chưa gắn thẻ vẫn cần được phân bổ riêng.

![Biểu đồ chi phí theo ngày trong AWS Cost Explorer](../../../images/5-Workshop/console/cost-daily.jpg)

*Hình 5.8.1. Cost Explorer hiển thị chi phí hằng ngày của các dịch vụ trong phạm vi bộ lọc đang áp dụng.*

Cả hai ngân sách tháng đều hiển thị mức chi 2,77 USD trên hạn mức 100 USD và dự báo 2,90 USD. Vì phạm vi hai ngân sách có thể trùng nhau, cộng hai số tiền có thể khiến cùng một khoản chi bị tính hai lần. Riêng thông báo ngân sách không dừng tác vụ.

![Chi phí tháng và dự báo trong AWS Budgets](../../../images/5-Workshop/console/budget.jpg)

*Hình 5.8.2. AWS Budgets hiển thị chi phí thực tế và dự báo theo tháng của tài khoản. Đây không phải chi phí của một lần phân tích ảnh.*

## 5.8.3 Trạng thái tài nguyên cuối phiên {#part-5-8-3}

Lúc 20:41 ngày 30/12/2026 theo giờ Việt Nam, cụm ECS vẫn hoạt động nhưng không có tác vụ đang chạy hoặc chờ chạy. Ảnh chụp chỉ cho biết trạng thái cụm tại một thời điểm. Ảnh không cho biết ARN của tác vụ hay xác nhận lượt xử lý E1.73 đã chuyển sang `FINISHED`.

![Tổng quan cụm ECS không có tác vụ đang chạy hoặc đang chờ](../../../images/5-Workshop/console/ecs-check.jpg)

*Hình 5.8.3. Cụm ECS vẫn hoạt động dù số tác vụ đang chạy và đang chờ đều bằng không.*

[Ảnh chụp SQS](../5.4-s3-sqs/#part-5-4-2) và bảng tổng quan ECS được ghi ở hai thời điểm khác nhau. Số liệu dưới đây thuộc **E1.72**. Chúng mô tả phiên trước chứ không phải số đo đồng thời của công việc E1.73.

| Sau E1.72 · 30/12/2026 02:45 UTC | Giá trị |
|---|---:|
| ECS RUNNING / PENDING | 0 / 0 |
| SQS visible / in flight / delayed | 0 / 0 / 0 |

Đóng trình duyệt không giải phóng tài nguyên đám mây. Khi tạm dừng hệ thống, việc tiếp nhận ảnh mới dừng trước, còn dispatcher và hàm giám sát tiếp tục theo dõi tác vụ hiện có. Cả hai hàng đợi đều có cơ chế bảo vệ `prevent_destroy` của Terraform. Phiên bản ảnh gốc, mã băm RC8, bản kê khai và nhật ký liên quan phục vụ việc đối chiếu về sau. Hồ sơ chưa có xác nhận xóa tài nguyên hoặc hóa đơn cuối cùng tách riêng cho dự án.

**Tài liệu nền E1.72**

- [infra/aws-e1/integration/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/README.md)
