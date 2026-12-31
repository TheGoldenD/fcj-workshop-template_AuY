---
title: "Lưu trữ ảnh và chuyển giao công việc với Amazon S3 và Amazon SQS"
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
aliases: ["/vi/5-workshop/5.4-host-frontend-s3/"]
---

Amazon S3 lưu ảnh và các tệp đầu ra. Amazon SQS chỉ chuyển mã công việc. Nhờ đó, chương trình xử lý lấy đúng phiên bản ảnh mà API đã chấp nhận ngay cả khi ảnh tải lên sau có cùng tên.

[Tải ảnh lên S3](#part-5-4-1) · [Thử lại trên SQS](#part-5-4-2) · [Kết quả](#part-5-4-3)

## 5.4.1 Phiên bản ảnh đầu vào và các tệp đầu ra {#part-5-4-1}

Trình duyệt tải ảnh trực tiếp lên bucket riêng có bật quản lý phiên bản bằng URL ký sẵn có hiệu lực tải lên trong mười phút. Khóa xác định vị trí lưu, mã phiên bản xác định lần tải lên và giá trị băm xác định nội dung tệp. Mã hóa lại ảnh JPEG có thể làm thay đổi giá trị băm dù ảnh trông vẫn như cũ.

| Trường | Tình huống có thể phát hiện hoặc ngăn chặn |
|---|---|
| `Content-Type`, `Content-Length` | Sai loại dữ liệu hoặc tệp bị cắt ngắn. |
| `If-None-Match: *` | PUT ghi đè đối tượng hiện có tại khóa đích. |
| `x-amz-checksum-sha256` | Dữ liệu tải lên thay đổi. S3 nhận mã băm biểu diễn bằng Base64. |
| `x-amz-server-side-encryption` | Cấu hình không khớp yêu cầu `AES256`. |

Review API đối chiếu siêu dữ liệu của đối tượng với bản ghi công việc. Chương trình xử lý đọc đúng phiên bản đã tiếp nhận tại `inputs/jobs/<job_id>/image.jpg`. Hai ảnh chụp E1.72 dưới đây thể hiện tệp đầu vào và bộ kết quả tương ứng trong `predictions/`.

![Đối tượng đầu vào có mã phiên bản riêng trên S3.](../../../images/5-Workshop/console/s3-input.jpg)

*Đối tượng đầu vào có mã phiên bản riêng trên S3.*

![Thư mục kết quả có 13 tệp đầu ra và một tệp kê khai riêng là `completed.json`.](../../../images/5-Workshop/console/s3-results.jpg)

*Thư mục kết quả có 13 tệp đầu ra và một tệp kê khai riêng là `completed.json`.*

Truy vấn siêu dữ liệu dưới đây tham chiếu đến một phiên bản cụ thể. Điều này giúp tránh ghép kết quả cũ với ảnh mới khi đánh giá lại.

```sh
aws s3api head-object --bucket "$BUCKET" --key "$INPUT_KEY" --version-id "$VERSION_ID" --checksum-mode ENABLED --query '[VersionId,ContentLength,ContentType,ChecksumSHA256,ServerSideEncryption]'
```

## 5.4.2 Cơ chế chuyển tin nhắn và thử lại {#part-5-4-2}

Sau khi hàm giám sát xác nhận lượt xử lý, dispatcher chuyển trạng thái từ `ARMED` sang `SPENT`. Dispatcher gửi mã công việc vào hàng đợi Standard rồi gọi ECS bằng một yêu cầu riêng. Hàng đợi giữ tin nhắn trong lúc chương trình xử lý khởi động.

![Dispatcher khởi chạy Fargate độc lập với quá trình chuyển tin nhắn của SQS.](../../../images/5-Workshop/guides/queue-delivery-vi.svg)

*Hình 5.4.1. Dispatcher gửi mã công việc vào Amazon SQS và khởi chạy riêng một tác vụ Fargate. Worker nhận tin nhắn từ SQS. Tin nhắn vượt quá số lần nhận cho phép sẽ chuyển sang hàng đợi lỗi.*

Tin nhắn chỉ chứa phiên bản cấu trúc dữ liệu và mã công việc, không chứa ảnh hay URL ký sẵn:

   ```json
   {"schema_version": 1, "job_id": "e1730123456789abcdef0123456789ab"}
   ```

![Hàng đợi chính và hàng đợi thư lỗi (DLQ) lưu tin nhắn ở những giai đoạn chuyển giao khác nhau.](../../../images/5-Workshop/console/sqs-list.jpg)

*Hàng đợi chính và hàng đợi thư lỗi (DLQ) lưu tin nhắn ở những giai đoạn chuyển giao khác nhau.*

![Thời gian ẩn bắt đầu khi chương trình xử lý nhận tin nhắn. Thời gian lưu giữ giới hạn khoảng thời gian tin nhắn tồn tại trong SQS.](../../../images/5-Workshop/console/sqs-e1.jpg)

*Thời gian ẩn bắt đầu khi chương trình xử lý nhận tin nhắn. Thời gian lưu giữ giới hạn khoảng thời gian tin nhắn tồn tại trong SQS.*

| Cấu hình | Ảnh hưởng đến việc chuyển tin nhắn |
|---|---|
| Standard | Tin nhắn có thể đến nhiều lần. Trạng thái đã lưu ngăn việc xử lý lại một công việc đã thành công. |
| Long polling · 20 giây | Lệnh nhận có thể trả về ngay khi có tin. Tác vụ sẵn sàng không phải đợi đủ 20 giây. |
| Thời gian ẩn · 900 giây | Sau khi nhận, tin tạm ẩn. Khi nhận quyền xử lý, worker cũng giữ quyền trong 900 giây. |
| Lưu tin · 4 ngày | Giới hạn thời gian giữ tin trong hàng đợi chính. Tệp S3 có vòng đời riêng. |
| SSE-SQS | SQS quản lý mã hóa khi lưu. Vai trò của tác vụ vẫn cần quyền truy cập hàng đợi. |
| DLQ · 14 ngày | Hàng đợi riêng lưu những tin bị chuyển theo chính sách redrive để điều tra. |

Chương trình xử lý cho phép **ba lần thử**. Theo chính sách chuyển tin nhắn lỗi, SQS chuyển tin nhắn sang DLQ sau **năm lần nhận**. Kể cả khi chương trình không giành được quyền xử lý, SQS vẫn tính một lần nhận. Vì thế, công việc có thể chuyển sang `FAILED` trước khi tin nhắn vào DLQ.

Nếu có lỗi sau khi nhận quyền xử lý, trạng thái chuyển thành `RETRY_PENDING` hoặc `FAILED`. Khi đó, chương trình yêu cầu ẩn tin nhắn trong 60 giây. Tin nhắn xuất hiện lại không tự khởi chạy tác vụ Fargate khác. Nếu chỉ bước xác nhận xóa tin nhắn bị lỗi sau `SUCCEEDED`, lần nhận sau có thể xóa tin trùng mà không chạy lại mô hình.

## 5.4.3 Hoạt động của hàng đợi và tính toàn vẹn của kết quả {#part-5-4-3}

Các bộ đếm SQS dưới đây chỉ mang tính gần đúng. Hàng đợi trống có thể do chương trình đã nhận tin nhắn hoặc do dispatcher chưa gửi tin. Với công việc ở trạng thái `UPLOADED`, nhật ký điều phối và DLQ giúp phân biệt hai trường hợp này. Bằng chứng về kết quả đầy đủ là 13 tệp khớp với danh sách trong [phần xác minh tệp nén](../5.7-system-integration-and-testing/#part-5-7-4).

```sh
aws sqs get-queue-attributes --region ap-southeast-2 \
  --queue-url "$QUEUE_URL" \
  --attribute-names VisibilityTimeout MessageRetentionPeriod \
    ReceiveMessageWaitTimeSeconds ApproximateNumberOfMessages \
    ApproximateNumberOfMessagesNotVisible ApproximateNumberOfMessagesDelayed \
  --query Attributes
```

**Tài liệu nền E1.72**

- [infra/aws-e1/s3.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/s3.tf)
- [infra/aws-e1/sqs.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/sqs.tf)
- [services/research_v1/dispatcher/dispatcher_e1.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/dispatcher/dispatcher_e1.py)
