---
title: "Giới thiệu"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

## 5.1.1 Tổng quan môi trường AWS {#part-5-1-1}

MarsTriage AI phân chia ảnh do xe tự hành chụp trên Sao Hỏa thành bốn loại địa hình. Ở phiên bản AWS, người dùng chọn ảnh và xem kết quả trên trình duyệt. Một tác vụ Fargate chạy mô hình khi có yêu cầu. Mã công việc liên kết ảnh đầu vào với kết quả dự đoán, nhật ký xử lý và tệp nén đầu ra.

Môi trường E1.73 chạy tại **Châu Á Thái Bình Dương (Sydney)** (`ap-southeast-2`). Các tài nguyên của dự án dùng tiền tố `marstriage-ai-e1-dev-`. Hàm *Observer* trên sơ đồ kiến trúc có tên `deadline` trong AWS Lambda.

| Tài nguyên AWS | Tên / Cấu hình | Vai trò trong hệ thống |
|---|---|---|
| **Amazon Cognito** | User Pool · OAuth 2.0 + PKCE | Xác thực người rà soát trước khi gửi ảnh. |
| **Amazon API Gateway** | HTTP API · JWT · `/web/jobs` | Xác minh token và chuyển yêu cầu đến Review API. |
| **AWS Lambda** | `review-api` | Kiểm tra quyền sở hữu, cấp URL tải lên và xác minh ảnh đã tải. |
| **Amazon S3** | `inputs/jobs/` · `predictions/` | Lưu phiên bản ảnh đầu vào, 13 tệp kết quả và bản kê hoàn tất. |
| **Amazon DynamoDB** | `jobs` · `job_id` | Theo dõi tác vụ và phiên bản ảnh. Bảng điều phối riêng quản lý lượt chạy và hạn mức ngày. |
| **AWS Lambda** | `dispatcher` | Kiểm tra lượt đã giữ, đưa mã tác vụ vào hàng đợi và khởi chạy Fargate. |
| **Amazon SQS** | `inference-jobs` · Standard + DLQ | Chuyển mã tác vụ cho worker và đưa tin vượt ngưỡng nhận vào hàng đợi lỗi. |
| **Amazon ECR** | `marstriage-ai/dev/inference` | Lưu ảnh container RC8 mà định nghĩa tác vụ tham chiếu bằng digest. |
| **Amazon ECS on AWS Fargate** | `queue-worker:1` · ARM64 · 2 vCPU · 4 GiB | Chạy SegFormer-B0 trên ảnh đã chọn và ghi kết quả lên S3. |
| **Amazon EventBridge** | `rate(1 minute)` | Gọi hàm giám sát mỗi phút khi bật On-demand. |
| **AWS Lambda** | `deadline` | Gửi tín hiệu giám sát và yêu cầu dừng nếu tác vụ còn chạy ở giây 630. |
| **AWS IAM** | `worker-execution` · `worker-task` | Tách quyền tải ảnh container và ghi log khỏi quyền truy cập dữ liệu và hàng đợi. |
| **Amazon CloudWatch Logs** | `/ecs/marstriage-ai-e1-dev/worker` | Lưu nhật ký worker trong 7 ngày để truy vết theo mã tác vụ. |

## 5.1.2 Từ đăng nhập đến khi nhận kết quả {#part-5-1-2}

Trình duyệt gửi yêu cầu đến API nhưng tải ảnh lên và nhận kết quả trực tiếp qua Amazon S3. Các mũi tên màu xanh biểu thị luồng truyền tệp. Đường nét đứt thể hiện cách hàm giám sát tiếp tục theo dõi tác vụ ngay cả khi người dùng đóng trình duyệt.

![Chín bước xử lý ảnh trên AWS từ Cognito đến ECS Fargate và S3](../../../images/5-Workshop/guides/end-to-end-workflow.png)

*Trình duyệt tải tệp trực tiếp lên và xuống từ S3. API quản lý trạng thái tác vụ và quyền tải kết quả.*

1. **Amazon Cognito** xác thực người dùng qua OAuth 2.0 với PKCE. Trình duyệt nhận token để gọi API.
2. **API Gateway** xác minh JWT. Review API chạy trên Lambda kiểm tra quyền, tạo bản ghi tác vụ trong DynamoDB và trả URL tải lên có thời hạn.
3. **Trình duyệt** gửi ảnh trực tiếp đến S3 qua URL được cấp. Sau khi xử lý xong, trình duyệt cũng tải kết quả từ S3 theo chiều ngược lại.
4. **Review API** gọi `HeadObject` để kiểm tra phiên bản, kích thước, kiểu tệp, mã băm và mã hóa. Khi chấp nhận tác vụ, hệ thống chốt phiên bản ảnh, giữ lượt chạy và tăng bộ đếm ngày trong cùng một giao dịch DynamoDB.
5. **Review API** gọi Dispatcher bất đồng bộ. Dispatcher kiểm tra lượt chạy và chờ tín hiệu giám sát khớp với tác vụ.
6. **Dispatcher** gửi mã tác vụ vào SQS. Worker sẽ dùng mã này để tra phiên bản ảnh cần đọc.
7. **Dispatcher** gọi `RunTask` của ECS để khởi chạy một tác vụ trên Fargate. Trong lúc container khởi động, mã tác vụ vẫn nằm trong SQS.
8. **Worker** đọc thông điệp từ SQS và dùng phép cập nhật có điều kiện trong DynamoDB để nhận quyền xử lý. Nếu tác vụ đã thành công, worker bỏ qua bước suy luận.
9. **Worker** đọc đúng phiên bản ảnh đã xác minh trên S3, chạy SegFormer-B0 rồi ghi 13 tệp kết quả và bản kê `completed.json` lên S3. Worker cập nhật trạng thái thành công trong DynamoDB trước khi xóa thông điệp khỏi SQS.

Bảng điều khiển định kỳ lấy trạng thái từ API. Công việc có thể đã ở trạng thái `SUCCEEDED` khi container vẫn đang tắt. Dispatcher chỉ giải phóng lượt xử lý sau khi [tác vụ tương ứng đã dừng](../5.5-ecs-fargate/#part-5-5-4). Vì vậy, người dùng có thể xem được kết quả trước khi hệ thống sẵn sàng nhận ảnh tiếp theo.

## 5.1.3 Phân vùng và đánh giá địa hình {#part-5-1-3}

Nhóm sử dụng mô hình SegFormer-B0 đã học từ ảnh có nhãn của AI4MARS. Mô hình gán nhãn cho từng điểm ảnh trên lưới 256 × 256. Lớp phủ màu giúp nhận ra sai lệch nhỏ, đặc biệt ở mép đá.

![Lớp phủ thể hiện ranh giới giữa các vùng địa hình dự đoán trên ảnh gốc.](../../../images/5-Workshop/demo/aws-mask.jpg)

*Lớp phủ thể hiện ranh giới giữa các vùng địa hình dự đoán trên ảnh gốc.*

| Lớp dữ liệu | Ý nghĩa |
|---|---|
| **Mặt nạ** | Mã lớp tại từng điểm ảnh: 0 là đất, 1 là đá gốc, 2 là cát và 3 là đá lớn. |
| **Độ tin cậy** | Xác suất của lớp dự đoán sau khi hiệu chỉnh. |
| **Entropy** | Giá trị cao khi mô hình gán xác suất gần nhau cho nhiều lớp. |

Dù có độ tin cậy cao, đường biên dự đoán vẫn có thể bám theo bóng đổ thay vì mép đá. Giao diện Local lưu riêng mặt nạ gốc và phần chỉnh sửa của người đánh giá. Bộ kết quả trên AWS giữ lại dự đoán ban đầu để [đối chiếu và đánh giá](../5.7-system-integration-and-testing/).

**Tài liệu nền E1.72**

- [README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/README.md)
- [services/research_v1/inference/bundle/MODEL_CARD.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/bundle/MODEL_CARD.md)
