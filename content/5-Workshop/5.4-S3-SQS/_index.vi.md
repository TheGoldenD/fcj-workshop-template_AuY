---
title: "Cấu hình Amazon S3 và Amazon SQS"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases: ["/vi/5-workshop/5.4-host-frontend-s3/"]
---

**Trong trang này:** [Tải ảnh](#part-5-4-2) · [Hàng đợi](#part-5-4-3) · [Thời hạn](#part-5-4-4) · [Thử lại](#part-5-4-5) · [Xác minh](#part-5-4-6)

## 5.4.1 Đối chiếu ảnh với bản ghi tác vụ {#part-5-4-1}

Với một ảnh JPEG, hãy ghi **mã tác vụ**, **khóa đối tượng S3** và **mã phiên bản**. Dùng mã tác vụ để tra bản ghi DynamoDB, khóa để tìm tệp và mã phiên bản để đọc đúng dữ liệu worker đã xử lý. Nếu chỉ mở phiên bản mới nhất, bạn có thể đối chiếu mặt nạ cũ với một ảnh khác.

Mở bucket dữ liệu trên S3. Trong **Properties**, kiểm tra tính năng lưu phiên bản và cấu hình mã hóa mặc định. Trong **Permissions**, kiểm tra Block Public Access. Vào **Objects**, bật **Show versions** rồi tìm tệp của tác vụ đang xét.

## 5.4.2 Xác minh ảnh tải lên qua URL ký sẵn {#part-5-4-2}

URL ký sẵn cho phép trình duyệt tải ảnh trực tiếp lên đúng khóa S3. Ứng dụng E1 yêu cầu thời hạn 10 phút cho lệnh PUT. Hãy giữ nguyên tệp đã chọn vì việc mã hóa lại ảnh JPEG sẽ thay đổi mã băm dù ảnh xem trước vẫn giống nhau.

| Trường | Tình huống có thể phát hiện hoặc ngăn chặn |
|---|---|
| `Content-Type`, `Content-Length` | Sai loại dữ liệu hoặc tệp bị cắt ngắn. |
| `If-None-Match: *` | PUT ghi đè đối tượng hiện có tại khóa đích. |
| `x-amz-checksum-sha256` | Dữ liệu tải lên thay đổi. S3 nhận mã băm biểu diễn bằng Base64. |
| `x-amz-server-side-encryption` | Cấu hình không khớp yêu cầu `AES256`. |

1. Tìm bucket có bật lưu phiên bản trong `s3.tf`. Dùng lượt chạy có sẵn hoặc lần tải ảnh duy nhất ở [mục 5.7](../5.7-system-integration-and-testing/#part-5-7-3). Ghi phiên bản, kích thước và mã băm trên S3.
2. Đối chiếu các giá trị trên với kết quả kiểm tra của Review API. Nếu ảnh hợp lệ, API chốt phiên bản trong DynamoDB, giữ lượt chạy (`ARMED`) và cập nhật hạn mức trong cùng một giao dịch.
3. API gọi Dispatcher bất đồng bộ. Sau khi nhận tín hiệu giám sát khớp với lượt đã giữ, Dispatcher chuyển trạng thái sang `SPENT`, gửi mã tác vụ vào SQS rồi gọi `RunTask` của ECS.

Tìm `inputs/jobs/<job_id>/image.jpg` và tiền tố tương ứng trong `predictions/`. Hai ảnh dưới đây minh họa phiên E1.72. Khi kiểm tra E1.73, hãy tra theo mã tác vụ của bạn.

![Phiên bản ảnh đầu vào trên S3](../../../images/5-Workshop/console/s3-input.jpg)

*Trong ví dụ E1.72 này, mở thẻ **Versions** của ảnh đầu vào và đối chiếu mã phiên bản với bản ghi tác vụ.*

![Danh sách tệp kết quả và bản kê](../../../images/5-Workshop/console/s3-results.jpg)

*Tiền tố này có 14 đối tượng: 13 tệp kết quả và bản kê `completed.json`. Bản kê nằm ngoài bộ 13 tệp tải về.*

**Kiểm tra đầu vào mà không tải ảnh xuống.** Khai báo bucket, khóa và phiên bản của cùng một tác vụ. Đối chiếu siêu dữ liệu trả về với bản ghi API. S3 trả mã băm ở dạng Base64. Hãy đổi về cùng định dạng với SHA-256 đã ghi trước khi so sánh. Không dùng ETag thay cho SHA-256.

```sh
aws s3api head-object --bucket "$BUCKET" --key "$INPUT_KEY" --version-id "$VERSION_ID" --checksum-mode ENABLED --query '[VersionId,ContentLength,ContentType,ChecksumSHA256,ServerSideEncryption]'
```

## 5.4.3 Vì sao dùng hàng đợi Standard? {#part-5-4-3}

**SQS chuyển mã tác vụ, còn S3 lưu ảnh.** Dispatcher gửi mã vào hàng đợi Standard rồi gọi một lệnh riêng để khởi chạy tác vụ Fargate. Worker nhận mã từ hàng đợi và tra phiên bản ảnh trong DynamoDB. Nếu nhận lại thông điệp cũ, worker không nhất thiết phải chạy lại mô hình.

![Dispatcher gửi mã vào SQS và khởi chạy worker bằng lệnh riêng. Worker đọc hàng đợi, nhận quyền xử lý trong DynamoDB và lấy ảnh từ S3.](../../../images/5-Workshop/guides/queue-delivery-vi.svg)

*Hình 5.4.1. Theo dõi mã tác vụ qua SQS và ảnh đầu vào từ S3. Mũi tên nét đứt chỉ nơi SQS chuyển thông điệp khi vượt giới hạn số lần nhận.*

1. Đối chiếu `job_id` trong thông điệp mẫu với bản ghi tác vụ. Hàng đợi không chứa URL ký sẵn hay dữ liệu ảnh.

   ```json
   {"schema_version": 1, "job_id": "e1730123456789abcdef0123456789ab"}
   ```

2. Trong `sqs.tf`, kiểm tra chính sách chuyển thông điệp lỗi của hàng đợi chính. Xác định hàng đợi lỗi (DLQ) và đối chiếu `maxReceiveCount = 5`.
3. Mở **Monitoring** để xem trạng thái hàng đợi. Không nhận hoặc xóa thông điệp thủ công. Khi bạn nhận tin, worker sẽ không thấy tin đó trong thời gian ẩn.

![Hàng đợi chính và hàng đợi lỗi](../../../images/5-Workshop/console/sqs-list.jpg)

*Kiểm tra cả hàng đợi chính và DLQ. Hàng đợi trống chưa đủ để xác nhận mô hình đã xử lý thành công.*

![Thời gian ẩn và lưu thông điệp SQS](../../../images/5-Workshop/console/sqs-e1.jpg)

*Đối chiếu cấu hình với bảng dưới đây. Thời gian ẩn bắt đầu khi worker nhận thông điệp.*

## 5.4.4 Kiểm tra cấu hình và thời gian chờ của hàng đợi {#part-5-4-4}

| Thông số | Ảnh hưởng đến bài thực hành |
|---|---|
| Standard | Tin có thể xuất hiện lại. Kiểm tra trạng thái đã lưu trước khi suy luận. |
| Long polling · 20 giây | Lệnh nhận có thể trả về ngay khi có tin. Tác vụ sẵn sàng không phải đợi đủ 20 giây. |
| Thời gian ẩn · 900 giây | Sau khi nhận, tin tạm ẩn. Khi nhận quyền xử lý, worker cũng giữ quyền trong 900 giây. |
| Lưu tin · 4 ngày | Giới hạn thời gian giữ tin trong hàng đợi chính. Tệp S3 có vòng đời riêng. |
| SSE-SQS | SQS quản lý mã hóa khi lưu. Vai trò của tác vụ vẫn cần quyền truy cập hàng đợi. |
| DLQ · 14 ngày | Hàng đợi riêng lưu những tin bị chuyển theo chính sách redrive để điều tra. |

## 5.4.5 Phân biệt số lần nhận tin và số lần chạy mô hình {#part-5-4-5}

Đối chiếu `queue_worker.py` với `sqs.tf`. Ứng dụng cho phép **ba lần thử xử lý** mỗi tác vụ. Chính sách chuyển thông điệp lỗi của SQS dựa trên **năm lần nhận**. Worker có thể nhận tin trùng hoặc không giành được quyền xử lý mà chưa chạy mô hình. Vì vậy tác vụ có thể đã ở trạng thái `FAILED` dù thông điệp chưa xuất hiện trong DLQ.

**Tình huống A.** Suy luận phát sinh ngoại lệ sau khi worker đã nhận quyền. Worker ghi `RETRY_PENDING` hoặc `FAILED` theo bộ đếm và yêu cầu đặt thời gian ẩn thành 60 giây trên nhánh lỗi này. Tin hiện lại không tự khởi chạy Fargate. Hãy kiểm tra bộ điều phối trước khi lập kế hoạch khôi phục.

**Tình huống B.** Worker đã ghi `SUCCEEDED` nhưng xóa tin thất bại. Khi nhận lại, worker đọc trạng thái thành công để xác nhận tin mà không chạy mô hình lần hai. Đối chiếu phiên bản kết quả và nhật ký trước khi tính đây là hai tác vụ.

## 5.4.6 Xác minh một chu trình đầy đủ {#part-5-4-6}

1. Trước lượt thử riêng, ghi số thông điệp hiển thị, đang trì hoãn và đang xử lý trong hàng đợi chính cùng số tin trong DLQ. Dùng thẻ Monitoring, không nhận tin thủ công.
2. Dùng mã tác vụ để đối chiếu phiên bản ảnh trên S3 với luồng nhật ký worker và tiền tố kết quả.
3. Mở `completed.json`. So tên và mã băm của 13 tệp. Nếu thiếu tệp, giữ bản kê rồi xem nhật ký worker trước khi gửi lại.

### Thực hành · Đọc thuộc tính hàng đợi mà không nhận tin

Đặt `QUEUE_URL` theo URL hàng đợi E1 trong Console. Giữ phản hồi ở máy cá nhân nếu có mã tài khoản. Ghi ba số đếm gần đúng kèm thời điểm. Lặp lại sau khi worker thoát rồi đối chiếu cả hai lần với nhật ký worker.

```sh
aws sqs get-queue-attributes --region ap-southeast-2 \
  --queue-url "$QUEUE_URL" \
  --attribute-names VisibilityTimeout MessageRetentionPeriod \
    ReceiveMessageWaitTimeSeconds ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible ApproximateNumberOfMessagesDelayed \
  --query Attributes
```

Nếu có thông điệp đang xử lý, worker có thể vẫn đang chạy. Nếu hàng đợi trống nhưng trạng thái vẫn là `UPLOADED`, hãy kiểm tra nhật ký Dispatcher, URL hàng đợi và DLQ trước khi thử lại. Xem cách xác minh bộ tệp ở [mục 5.7](../5.7-system-integration-and-testing/#part-5-7-6).

**Tài liệu nền E1.72**

- [infra/aws-e1/s3.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/s3.tf)
- [infra/aws-e1/sqs.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/sqs.tf)
- [services/research_v1/dispatcher/dispatcher_e1.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/dispatcher/dispatcher_e1.py)
