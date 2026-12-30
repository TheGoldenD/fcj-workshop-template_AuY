---
title: "Giới thiệu"
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

Mặt nạ màu có bám sát mép tảng đá hay bao trùm cả phần bóng đổ? Hãy đối chiếu dự đoán với ảnh gốc để tìm câu trả lời.

Trong bài thực hành này, bạn sẽ rà soát một ảnh bằng **MarsTriage AI** và theo dõi quá trình xử lý trên AWS. Khi hoàn thành, bạn có thể giải thích cách mô hình tạo mặt nạ phân vùng và lý do bạn giữ nguyên hoặc sửa nhãn.

## 5.1.1 Từ ảnh chụp của xe tự hành đến bản đồ địa hình {#part-5-1-1}

Một ảnh có thể chứa cả đất, đá nền, cát và đá lớn. Để biết mỗi loại nằm ở đâu, MarsTriage AI dùng **phân vùng ngữ nghĩa**. Mô hình SegFormer-B0 E1 dự đoán một trong bốn lớp cho từng điểm ảnh trên lưới 256 × 256. Khi gán màu cho các lớp và phủ lên ảnh gốc, ta có thể thấy đường biên nào bám theo địa hình và đường biên nào cần xem lại.

![Đối chiếu mặt nạ màu với ảnh gốc](../../../images/5-Workshop/demo/aws-mask.jpg)

*Chọn một đường biên dễ nhận ra trên cả hai ảnh để đối chiếu lại ở mục 5.7.*

## 5.1.2 Hai cách thực hành với cùng một ảnh {#part-5-1-2}

- **Local** — Trên máy đã có mô hình, chạy suy luận bằng CPU, chỉnh một vùng nhỏ và xuất riêng mặt nạ gốc cùng bản hiệu chỉnh. Nếu chỉ có bản demo ngoại tuyến, bạn có thể xem ví dụ dựng sẵn.
- **AWS On-demand** — Đăng nhập, gửi ảnh và theo dõi mã tác vụ cho đến khi nhận đủ 13 tệp. Dùng cùng mã này để tìm phiên bản ảnh trên S3, trạng thái trong DynamoDB và nhật ký của worker trên CloudWatch.

Khi so sánh hai lượt, hãy kiểm tra vùng cắt và phần đệm trước. Nếu hai ảnh đầu vào lệch nhau, cùng một tọa độ có thể chỉ vào hai vùng địa hình khác nhau.

## 5.1.3 Đọc dự đoán và độ bất định {#part-5-1-3}

Nhóm đã huấn luyện SegFormer-B0 trên ảnh có nhãn của AI4MARS. Hãy xem ba lớp kết quả sau để chọn vùng cần kiểm tra kỹ hơn.

| Lớp kết quả | Cách kiểm tra |
|---|---|
| **Mặt nạ** | Đọc mã lớp tại từng điểm ảnh: 0 là đất, 1 là đá nền, 2 là cát, 3 là đá lớn. |
| **Độ tin cậy** | Xem xác suất đã hiệu chỉnh của lớp được dự đoán. |
| **Entropy** | Tìm vùng mà nhiều lớp có xác suất gần nhau. |

Phóng to đường biên đã chọn và đối chiếu với bản đồ entropy. Kiểm tra thêm một vùng có độ tin cậy cao vì mô hình vẫn có thể dự đoán sai ở đó. Nếu sửa nhãn, hãy ghi lại chi tiết nào trên ảnh gốc khiến bạn quyết định sửa.

## 5.1.4 Kiến trúc AWS và đường đi của dữ liệu {#part-5-1-4}

Bắt đầu từ **Web browser**. Theo mũi tên xanh để xem ảnh và kết quả đi qua đâu. Tiếp theo, lần theo mũi tên đen để xác định thành phần kiểm tra quyền, đưa mã tác vụ vào hàng đợi và khởi chạy worker. Đường nét đứt cho thấy Observer vẫn giám sát tác vụ khi người dùng đóng trình duyệt.

![Chín bước xử lý ảnh trên AWS từ Cognito đến ECS Fargate và S3](../../../images/5-Workshop/guides/end-to-end-workflow.png)

*Trình duyệt tải tệp trực tiếp lên và xuống từ S3. API quản lý trạng thái tác vụ và quyền tải kết quả.*

### Tổng quan môi trường AWS

Chọn **Asia Pacific (Sydney)** (`ap-southeast-2`). Khi tìm hàm Lambda, bảng, hàng đợi, họ tác vụ và vai trò IAM, thêm tiền tố ở [mục 5.3](../5.3-lambda-api-gateway/#part-5-3-3). Hàm Observer trong sơ đồ đề xuất có tên `deadline` trên Lambda.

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

## 5.1.5 Chín bước từ đăng nhập đến nhận kết quả {#part-5-1-5}

### Bước 1–3 · Đăng nhập và tải ảnh

1. **Amazon Cognito** xác thực người dùng qua OAuth 2.0 với PKCE. Trình duyệt nhận token để gọi API.
2. **API Gateway** xác minh JWT. Review API chạy trên Lambda kiểm tra quyền, tạo bản ghi tác vụ trong DynamoDB và trả URL tải lên có thời hạn.
3. **Trình duyệt** gửi ảnh trực tiếp đến S3 qua URL được cấp. Sau khi xử lý xong, trình duyệt cũng tải kết quả từ S3 theo chiều ngược lại.

### Bước 4–6 · Xác minh ảnh và xếp hàng

4. **Review API** gọi `HeadObject` để kiểm tra phiên bản, kích thước, kiểu tệp, mã băm và mã hóa. Khi chấp nhận tác vụ, hệ thống chốt phiên bản ảnh, giữ lượt chạy và tăng bộ đếm ngày trong cùng một giao dịch DynamoDB.
5. **Review API** gọi Dispatcher bất đồng bộ. Dispatcher kiểm tra lượt chạy và chờ tín hiệu giám sát khớp với tác vụ.
6. **Dispatcher** gửi mã tác vụ vào SQS. Worker sẽ dùng mã này để tra phiên bản ảnh cần đọc.

### Bước 7–9 · Chạy mô hình và lưu kết quả

7. **Dispatcher** gọi `RunTask` của ECS để khởi chạy một tác vụ trên Fargate. Trong lúc container khởi động, mã tác vụ vẫn nằm trong SQS.
8. **Worker** đọc thông điệp từ SQS và dùng phép cập nhật có điều kiện trong DynamoDB để nhận quyền xử lý. Nếu tác vụ đã thành công, worker bỏ qua bước suy luận.
9. **Worker** đọc đúng phiên bản ảnh đã xác minh trên S3, chạy SegFormer-B0 rồi ghi 13 tệp kết quả và bản kê `completed.json` lên S3. Worker cập nhật trạng thái thành công trong DynamoDB trước khi xóa thông điệp khỏi SQS.

**Rà soát kết quả.** Trình duyệt hỏi API về tiến độ. Sau khi API kiểm tra quyền sở hữu, trình duyệt tải kết quả từ S3 và đối chiếu mã băm. Ở chế độ Local, hãy lưu riêng bản hiệu chỉnh để có thể so sánh với mặt nạ gốc.

**Vì sao đã có kết quả mà hệ thống vẫn báo bận?** Worker có thể ghi `SUCCEEDED` trước khi container thoát. Dispatcher chỉ giải phóng lượt chạy sau khi xác nhận đúng tác vụ ECS đã chuyển sang `STOPPED`. Xem cách kiểm tra hai trạng thái này ở [mục 5.5](../5.5-ecs-fargate/#part-5-5-9).

## 5.1.6 Kết quả cần đạt {#part-5-1-6}

Chọn một mã tác vụ. Tìm phiên bản ảnh đầu vào trên S3, đối chiếu 13 tệp kết quả với bản kê và tìm bản ghi dừng của đúng tác vụ ECS. Cuối cùng, giải thích vì sao bạn giữ nguyên hoặc chỉnh một đường biên trên mặt nạ.

Dự trù 20 phút để đọc ví dụ hoặc 45–60 phút để lần theo một lượt trên môi trường đã chuẩn bị. Xem [cách ước tính chi phí](../5.8-cleanup-and-cost-management/) trước khi chạy trên AWS.

**Tài liệu nền E1.72**

- [README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/README.md)
- [services/research_v1/inference/bundle/MODEL_CARD.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/bundle/MODEL_CARD.md)

**Tiếp theo · [5.2 Chuẩn bị môi trường và tài nguyên](../5.2-environment-and-resource-preparation/)**
