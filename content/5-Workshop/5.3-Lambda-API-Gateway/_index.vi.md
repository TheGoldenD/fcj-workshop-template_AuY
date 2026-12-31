---
title: "Xác thực và quản lý công việc"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases: ["/vi/5-workshop/5.3-deploy-backend-ec2/"]
---

Trong MarsTriage AI, tải ảnh lên và tiếp nhận ảnh để phân tích là hai thời điểm khác nhau. API tạo bản ghi công việc trước. Chỉ khi ảnh đã qua xác minh, hệ thống mới giữ lượt xử lý và tính vào hạn mức trong ngày.

[Đăng nhập và Lambda](#part-5-3-1) · [Yêu cầu HTTP](#part-5-3-2) · [Bản ghi tác vụ](#part-5-3-3)

## 5.3.1 Xác thực danh tính và các hàm Lambda {#part-5-3-1}

Amazon Cognito xử lý đăng nhập bằng OAuth 2.0 với PKCE. Trình duyệt giữ token trong bộ nhớ. Cognito chuyển hướng người dùng về URL đã đăng ký, gồm máy chủ, cổng và đường dẫn của ứng dụng.

![Luồng đăng nhập Cognito, xác thực token và kiểm tra chủ sở hữu](../../../images/5-Workshop/guides/03-vi.svg)

*Hình 5.3.1. Cognito xác thực người dùng. API Gateway kiểm tra token trước khi chuyển yêu cầu đến Lambda.*

API Gateway kiểm tra bên phát hành và đối tượng nhận JWT. Sau đó, Review API xác định người gửi có quyền truy cập công việc hay không. Token hợp lệ không cho phép người dùng xem kết quả của người khác.

Ba hàm đảm nhiệm các phần việc khác nhau ở backend. Cấu hình gốc trong `lambda.tf` cùng với cấu hình kích hoạt trong `activation/main.tf` quyết định thời gian chờ và số lượt chạy đồng thời. Mã đóng gói E1.73 liên kết từng hàm với gói phát hành và giá trị băm tương ứng.

| Hàm | Cấu hình cần đối chiếu | Bằng chứng sau khi chạy |
|---|---|---|
| Review API | 512 MiB, 30 giây. Đọc danh tính, kiểm tra metadata của S3 và yêu cầu điều phối. | Mã tác vụ và phiên bản đầu vào đã chốt. |
| Dispatcher | 256 MiB, 900 giây khi E1.73 hoạt động. Gửi mã và khởi chạy tác vụ. | Tác vụ ECS khớp mã và trạng thái điều phối cuối. |
| Deadline | 128 MiB, tối đa 180 giây mỗi lượt gọi. Kiểm tra độc lập theo lịch. | Tín hiệu giám sát gắn với lượt đặt chỗ hiện tại. |

Truy vấn chỉ đọc dưới đây trả về tên hàm xử lý, bộ nhớ và thời gian chờ của phiên bản đã triển khai. Các trường này giúp phân biệt cấu hình thực tế với giá trị mặc định trong mã nguồn.

```sh
for suffix in review-api dispatcher deadline; do
  aws lambda get-function-configuration \
    --region ap-southeast-2 \
    --function-name "marstriage-ai-e1-dev-$suffix" \
    --query '[FunctionName,Handler,MemorySize,Timeout,LastUpdateStatus]' \
    --output table
done
```

## 5.3.2 Yêu cầu và phản hồi của API {#part-5-3-2}

Bốn tuyến API của E1.73 lần lượt đảm nhiệm việc tạo công việc, xác nhận tải lên, cung cấp trạng thái và trả kết quả. Nhờ nhận mã công việc ngay từ đầu, giao diện có thể truy vấn cùng một bản ghi mà không cần giữ kết nối HTTP trong suốt quá trình phân tích.

```text
POST /web/jobs
POST /web/jobs/{job_id}/complete-upload
GET  /web/jobs/{job_id}
GET  /web/jobs/{job_id}/results
```

![Các tuyến API Gateway sử dụng trình xác thực JWT](../../../images/5-Workshop/api-authorization.png)

*Hình 5.3.2. API Gateway dùng trình xác thực JWT để bảo vệ các tuyến API quản lý công việc trong hình.*

| Yêu cầu | Phản hồi hoặc tác động |
|---|---|
| Khởi tạo | API trả về `UPLOAD_PENDING`, mã công việc và URL PUT tạm thời. Tác vụ chưa khởi chạy. |
| PUT lên S3 | Trình duyệt gửi dữ liệu đến đúng khóa trên máy chủ S3. |
| Xác nhận | Khi tiếp nhận ảnh, API trả về `UPLOADED` và `input_version_id`. |
| Trạng thái | Các lần truy vấn đều tham chiếu đến cùng công việc và phiên bản ảnh. |
| Kết quả | Sau khi xử lý thành công, API cấp quyền truy cập [các tệp kết quả](../5.7-system-integration-and-testing/#part-5-7-3). |

API và bucket S3 có chính sách CORS riêng. Việc tạo công việc thành công chưa chứng minh trình duyệt có thể tải ảnh lên. Ví dụ dưới đây minh họa hai lần trao đổi với API trước và sau khi truyền ảnh qua S3. Mã công việc là ví dụ và một số giá trị đã được rút gọn.

```http
POST /web/jobs
Content-Type: application/json

{"request_id":"e1730123456789abcdef0123456789ab","content_type":"image/jpeg","size_bytes":320000,"sha256":"…"}

POST /web/jobs/e1730123456789abcdef0123456789ab/complete-upload
Content-Type: application/json

{}

HTTP/1.1 200 OK
{"job_id":"e1730123456789abcdef0123456789ab","status":"UPLOADED","input_version_id":"…"}
```

| Mã HTTP | Ý nghĩa trong E1.73 |
|---|---|
| 400 | Yêu cầu không hợp lệ. Mã công việc gồm `e173` và 28 ký tự thập lục phân viết thường. |
| 401 / 403 | Thiếu thông tin xác thực, thông tin không hợp lệ hoặc API hay S3 từ chối truy cập. |
| 409 | Xung đột khi tải lên, yêu cầu trùng lặp hoặc lượt xử lý đang bận, tùy nội dung phản hồi. |
| 429 | Hệ thống đã đạt hạn mức tiếp nhận chung trong ngày. |
| 503 | Chế độ HOLD hoặc chưa xác nhận được việc điều phối. Công việc có thể đã được tiếp nhận. |

## 5.3.3 Trạng thái công việc và hạn mức trong ngày {#part-5-3-3}

![Các trạng thái công việc và lượt xử lý riêng trong DynamoDB](../../../images/5-Workshop/guides/04-vi.svg)

*Hình 5.3.3. DynamoDB lưu riêng trạng thái công việc và lượt xử lý dùng chung. Công việc có thể hoàn tất trước khi hệ thống giải phóng lượt xử lý.*

Bảng công việc dùng `job_id` làm khóa. Các trường `status`, `input_key`, `input_version_id` và `attempt_count` cho biết tiến độ xử lý ứng với phiên bản ảnh nào. Lịch sử hiệu chỉnh được lưu riêng để giữ nguyên dự đoán gốc khi người đánh giá sửa nhãn.

Bảng điều phối dùng `name` làm khóa. Trong cùng một giao dịch, DynamoDB ghi nhận phiên bản ảnh, giữ lượt xử lý và tăng bộ đếm. Nếu ảnh bắt đầu tải lên lúc 23:59 nhưng được tiếp nhận lúc 00:01 thì lượt này thuộc ngày mới theo giờ Việt Nam (UTC+7). Giao dịch vẫn có hiệu lực ngay cả khi trình duyệt không nhận được phản hồi.

**Tài liệu nền E1.72**

- [services/research_v1/packaging/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/packaging/README.md)
- [infra/aws-e1/lambda.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/lambda.tf)
- [infra/aws-e1/integration/web.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/web.tf)
