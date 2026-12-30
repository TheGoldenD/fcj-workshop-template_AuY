---
title: "Triển khai backend với AWS Lambda và API Gateway"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
aliases: ["/vi/5-workshop/5.3-deploy-backend-ec2/"]
---

**Trong trang này:** [Đăng nhập](#part-5-3-2) · [Lambda](#part-5-3-3) · [Các tuyến API](#part-5-3-4) · [Bản ghi](#part-5-3-5) · [Lỗi HTTP](#part-5-3-6)

## 5.3.1 Theo dõi yêu cầu trong lúc mô hình xử lý ảnh {#part-5-3-1}

Hãy theo dõi một tác vụ từ lúc tải ảnh lên đến khi nhận kết quả. API trả mã tác vụ trước khi mô hình chạy nên trình duyệt có thể hỏi tiến độ mà không cần giữ kết nối ban đầu. Ảnh được tải trực tiếp lên S3.

API Gateway xác minh token rồi chuyển yêu cầu đến hàm Lambda Review API. Hàm này kiểm tra người gọi có quyền truy cập tác vụ hay không.

## 5.3.2 Cognito và quyền sở hữu tác vụ {#part-5-3-2}

![Xác thực và API](../../../images/5-Workshop/guides/03-vi.svg)

*Đăng nhập giúp xác định danh tính. Trước khi trả kết quả, API kiểm tra quyền sở hữu tác vụ.*

1. Trong Cognito, tìm **User Pool** của môi trường. Đây là nơi quản lý người dùng và xác định bên phát hành token. Mở **App Client** của trình duyệt và so sánh URL chuyển hướng với tên miền, cổng và đường dẫn thật. Chỉ cần sai cổng là trình duyệt có thể không quay lại ứng dụng sau đăng nhập.
2. Với PKCE, trình duyệt tạo một chuỗi xác minh, gửi giá trị thử thách dẫn xuất từ chuỗi đó rồi trình chuỗi gốc khi đổi mã ủy quyền lấy token. Ứng dụng giữ token trong bộ nhớ. Hãy đăng nhập từ giao diện và giữ tab mở trong lúc thực hành.
3. Đối chiếu issuer và audience của bộ xác thực JWT với User Pool và App Client. Sau đó ứng dụng đối chiếu chủ sở hữu đã xác thực với mã băm cấu hình. Tài khoản hợp lệ vẫn có thể gặp `403`. Biết mã tác vụ chưa đủ để đọc kết quả.

## 5.3.3 Xác minh các hàm Lambda đã triển khai {#part-5-3-3}

1. Trong Lambda, tìm tiền tố `marstriage-ai-e1-dev-`. Xác định API (`review-api`), điều phối (`dispatcher`) và giám sát thời hạn (`deadline`).
2. Trong `lambda.tf`, đối chiếu tệp ZIP, mã băm, vai trò và cấu hình của từng hàm với bản phát hành được duyệt. Kiểm tra bảng lưu tác vụ và bảng lưu đánh giá trong cấu hình DynamoDB.

| Hàm | Cấu hình cần đối chiếu | Bằng chứng sau khi chạy |
|---|---|---|
| Review API | 512 MiB, 30 giây. Đọc danh tính, kiểm tra metadata của S3 và yêu cầu điều phối. | Mã tác vụ và phiên bản đầu vào đã chốt. |
| Dispatcher | 256 MiB, 900 giây khi E1.73 hoạt động. Gửi mã và khởi chạy tác vụ. | Tác vụ ECS khớp mã và trạng thái điều phối cuối. |
| Deadline | 128 MiB, tối đa 180 giây mỗi lượt gọi. Kiểm tra độc lập theo lịch. | Tín hiệu giám sát gắn với lượt đặt chỗ hiện tại. |

Đọc `lambda.tf` cùng `activation/main.tf`. Cấu hình gốc có thể hiển thị timeout hoặc giới hạn đồng thời khác lúc kích hoạt. Đối chiếu tên hàm và mã băm gói do `ondemand/package.py` tạo, rồi xem thay đổi về quyền thực thi, biến môi trường và số lượt chạy đồng thời. Người vận hành triển khai cấu hình đã duyệt. Kiểm tra lại giá trị đang áp dụng trong **Configuration** trước khi tiếp nhận yêu cầu.

Khi có lỗi, hãy tìm hàm đã thực hiện lệnh gọi. Review API gọi Dispatcher bất đồng bộ. Dispatcher gọi ECS để chạy worker. Nếu tải ảnh thành công nhưng không thấy tác vụ ECS, hãy kiểm tra nhật ký Dispatcher.

### Thực hành · Đối chiếu bản phát hành mà không gọi hàm

Dùng lệnh chỉ đọc sau để đối chiếu bộ nhớ, thời gian chờ và tên hàm xử lý với bản phát hành đã duyệt. Nếu số liệu khác nhau, hãy kiểm tra cấu hình kích hoạt.

```sh
for suffix in review-api dispatcher deadline; do
  aws lambda get-function-configuration \
    --region ap-southeast-2 \
    --function-name "marstriage-ai-e1-dev-$suffix" \
    --query '[FunctionName,Handler,MemorySize,Timeout,LastUpdateStatus]' \
    --output table
done
```

## 5.3.4 Theo dõi bốn tuyến HTTP {#part-5-3-4}

**Dùng cùng một mã tác vụ cho các mục còn lại.** Nếu có dữ liệu từ lượt chạy trước, hãy dùng lại. Nếu được phép chạy trên AWS, mở thẻ **Network** của trình duyệt, làm theo [mục 5.7.3](../5.7-system-integration-and-testing/#part-5-7-3) một lần rồi quay lại đây với mã tác vụ. Nếu chỉ có mã nguồn, hãy dùng ví dụ ở mục [5.3.6](#part-5-3-6).

1. Mở `integration/web.tf`. Xác định HTTP API, Lambda integration và JWT authorizer. Đối chiếu issuer và audience với Cognito, rồi kiểm tra CORS cho đúng địa chỉ giao diện.
2. Kiểm tra bốn tuyến dưới đây trong cấu hình E1.73 đã duyệt. Bản mã nguồn E1.72 công khai có thể chưa có các tuyến này.
3. Đăng nhập bằng Cognito PKCE. Khi gửi ảnh, trình duyệt tạo mã mới bắt đầu bằng `e173`. Kiểm tra phản hồi cấp URL tải lên có thời hạn.

```text
POST /web/jobs
POST /web/jobs/{job_id}/complete-upload
GET  /web/jobs/{job_id}
GET  /web/jobs/{job_id}/results
```

Trình duyệt gửi ảnh lên S3 **giữa hai yêu cầu POST**. Không đưa token truy cập hoặc URL ký sẵn vào báo cáo và ảnh chụp.

![Các tuyến API được bảo vệ bằng JWT](../../../images/5-Workshop/api-authorization.png)

| Bước | Nội dung cần xem tại thẻ Network của trình duyệt |
|---|---|
| Tạo | Phản hồi có `UPLOAD_PENDING`, mã tác vụ và hướng dẫn PUT tạm thời. Bước này chưa cần worker. |
| PUT tới S3 | Kiểm tra khóa đối tượng, MIME và số byte. Máy chủ nhận ảnh khác với máy chủ API. |
| Xác nhận | Sau khi tiếp nhận, API trả `UPLOADED` và `input_version_id`. |
| Hỏi tiến độ | Mỗi phản hồi phải khớp mã tác vụ, checksum và phiên bản. Việc đọc tiến độ không tạo công việc mới. |
| Kết quả | Sau khi thành công, đối chiếu bộ tệp với mục 5.7. |

Trong API Gateway, theo **Routes → Integration** cho từng phương thức. Kiểm tra Lambda đích và stage đã triển khai. Đối chiếu nguồn được phép với đúng origin của trình duyệt. Nếu API hoạt động nhưng trình duyệt chặn PUT lên S3, hãy kiểm tra riêng CORS của bucket. Đọc phản hồi OPTIONS trước khi kết luận Lambda lỗi.

## 5.3.5 DynamoDB và cập nhật có điều kiện {#part-5-3-5}

![Trạng thái tác vụ và lượt chạy](../../../images/5-Workshop/guides/04-vi.svg)

*Các hàng trên cho biết trạng thái xử lý ảnh. Hàng cuối theo dõi lượt chạy. Ảnh có thể đã xử lý xong khi lượt chạy vẫn chưa được giải phóng.*

Trong **Explore items**, chọn bảng jobs và tra bằng khóa phân vùng `job_id`. Đọc `status`, `input_key`, `input_version_id` và `attempt_count` nếu có. Truy vấn trực tiếp bằng khóa phù hợp với việc đọc tiến độ nhiều lần. Lịch sử rà soát lưu riêng để việc sửa nhãn vẫn giữ được dự đoán ban đầu.

Bảng điều phối dùng `name` làm khóa. Trong cùng một giao dịch, DynamoDB ghi nhận tác vụ, giữ lượt chạy và tăng bộ đếm ngày. Hai người có thể cùng tải ảnh lên, nhưng tại một thời điểm chỉ một người giữ được lượt chạy.

### Điều gì xảy ra khi qua ngày mới?

Nếu bạn bắt đầu tải ảnh lúc 23:59 và API chấp nhận lúc 00:01 giờ Việt Nam, hệ thống tính lượt cho ngày mới. Mốc quyết định là thời điểm tiếp nhận ảnh.

Nếu trình duyệt mất phản hồi sau khi hệ thống đã tiếp nhận ảnh, hãy tra mã tác vụ cũ trước khi gửi lại. Hệ thống có thể đã tính lượt cho tác vụ đó.

## 5.3.6 Đọc phản hồi và chẩn đoán lỗi {#part-5-3-6}

Ví dụ dưới đây mô tả cấu trúc yêu cầu ban đầu và phản hồi khi xác nhận tải xong. Kích thước, mã tác vụ và giá trị rút gọn chỉ để minh họa. Hãy để ứng dụng tính checksum từ tệp thực.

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

Đối chiếu phản hồi GET của tác vụ hiện tại với giao diện. Nếu thiếu phản hồi khi tải ảnh, hãy tra trạng thái tác vụ trước khi thử lại.

| Phản hồi | Cách xử lý |
|---|---|
| 400 | Kiểm tra mã gồm `e173` và 28 ký tự thập lục phân viết thường. |
| 401 / 403 | Kiểm tra đăng nhập, chủ sở hữu và máy chủ trả lỗi. |
| 409 | Đọc thông báo để phân biệt ảnh không hợp lệ, yêu cầu trùng và lượt chạy đang bận. |
| 429 | Đối chiếu hạn mức chung và ngày tiếp nhận theo UTC+7. |
| 503 | Phân biệt HOLD và chưa xác nhận điều phối. Kiểm tra tác vụ cũ trước khi cân nhắc gửi mới. |

**Tài liệu nền E1.72**

- [services/research_v1/packaging/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/packaging/README.md)
- [infra/aws-e1/lambda.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/lambda.tf)
- [infra/aws-e1/integration/web.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/web.tf)
