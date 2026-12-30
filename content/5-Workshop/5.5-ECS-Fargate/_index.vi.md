---
title: "Phân tích ảnh bằng Amazon ECS và AWS Fargate"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases: ["/vi/5-workshop/5.5-configure-cloudfront/"]
---

Dự án khởi chạy một tác vụ Fargate độc lập cho mỗi ảnh được tiếp nhận. Tác vụ nạp mô hình, xử lý tối đa một tin nhắn rồi kết thúc. Hệ thống không cần duy trì máy chủ chờ việc, nhưng mỗi lần gửi ảnh đều có thêm thời gian khởi động container.

[Image trên ECR](#part-5-5-1) · [Cấu hình ECS](#part-5-5-2) · [Suy luận](#part-5-5-3) · [Vòng đời tác vụ](#part-5-5-4)

## 5.5.1 Ảnh container và phiên bản mô hình {#part-5-5-1}

Container RC8 đóng gói `segformer-b0-e1-20261201` cùng bộ giải mã ảnh, mã tiền xử lý và môi trường chạy. Định nghĩa tác vụ tham chiếu đến ảnh trên Amazon ECR bằng mã SHA-256. Khác với thẻ, mã băm xác định một bản dựng cụ thể. Với ảnh hỗ trợ nhiều nền tảng, bản kê khai Linux/ARM64 xác định biến thể mà Fargate sử dụng.

```sh
REPO=marstriage-ai/dev/inference
aws ecr describe-images --region ap-southeast-2 --repository-name "$REPO" --image-ids imageTag="$RELEASE_TAG" --query 'imageDetails[0].imageDigest'
```

![Kho ECR riêng lưu ảnh container của chương trình xử lý, tách biệt với các gói Lambda.](../../../images/5-Workshop/console/ecr-images.jpg)

*Kho ECR riêng lưu ảnh container của chương trình xử lý, tách biệt với các gói Lambda.*

Quy trình tạo RC8 cố định phiên bản ảnh nền Python 3.13 slim, xác minh mã băm của các gói wheel ARM64 có sẵn và chạy `pip check`. Để tái tạo bản dựng cần có ảnh nền trong bộ nhớ đệm, các tệp từ RC7, trọng số riêng và dữ liệu kiểm thử. Các lệnh sau mô tả quy trình đóng gói và kiểm tra. Định nghĩa tác vụ cho biết ảnh nào thực sự đã chạy.

```sh
.venv/bin/python -IB offline/rc8/build.py
sh offline/rc8/validate.sh
.venv/bin/python -IB offline/check_ci.py
```

## 5.5.2 Tài nguyên, mạng và quyền của tác vụ {#part-5-5-2}

Dispatcher gọi `RunTask` thay vì duy trì một dịch vụ ECS chạy liên tục. Định nghĩa tác vụ quy định tài nguyên cho mỗi lần chạy. RC8 dùng hai luồng cho OpenMP và MKL trong giới hạn này.

| Thuộc tính | Giá trị tham chiếu |
|---|---|
| Runtime | AWS Fargate · Linux/ARM64 |
| CPU | 2048 units (2 vCPU) |
| RAM | 4096 MiB (4 GiB) |
| Network | awsvpc |

![Định nghĩa tác vụ E1 cấp 2 vCPU và 4 GiB bộ nhớ cho chương trình xử lý Linux/ARM64.](../../../images/5-Workshop/console/ecs-definition.jpg)

*Định nghĩa tác vụ E1 cấp 2 vCPU và 4 GiB bộ nhớ cho chương trình xử lý Linux/ARM64.*

![Trường ảnh container xác định bản phát hành bằng mã băm thay vì chỉ dựa vào thẻ.](../../../images/5-Workshop/console/worker-image.jpg)

*Trường ảnh container xác định bản phát hành bằng mã băm thay vì chỉ dựa vào thẻ.*

Chương trình xử lý sử dụng chế độ mạng `awsvpc`. Mạng con cần kết nối ra ECR, S3, SQS, DynamoDB và CloudWatch Logs. Do chương trình chủ động lấy tin nhắn từ hàng đợi, tác vụ không cần mở cổng web để nhận kết nối. Vai trò thực thi phục vụ việc tải ảnh container và khởi tạo nhật ký. Vai trò tác vụ cấp quyền cho các yêu cầu của ứng dụng.

| Biến | Vai trò trong chương trình xử lý |
|---|---|
| `QUEUE_URL` | Trỏ đúng hàng đợi suy luận E1 tại Sydney. |
| `JOBS_TABLE` | Worker và API cùng đọc một bảng tác vụ. |
| `MAX_MESSAGES=1` | Mỗi lượt chạy xử lý tối đa một thông điệp. |
| `EXPECTED_ACCOUNT_ID` | Tài khoản khớp môi trường phát triển dự kiến. |
| `AWS_EC2_METADATA_DISABLED=true` | SDK bỏ qua tra cứu metadata máy EC2. Ứng dụng nhận quyền qua task role. |

Cấu hình tiến trình RC8 quy định các giá trị `uid=10001`, `NoNewPrivs=1`, `caps=0`, `root=ro`. Các thông số này mô tả tiến trình Linux, còn quyền truy cập tài nguyên AWS phụ thuộc vào vai trò tác vụ.

## 5.5.3 Xử lý ảnh và tạo kết quả {#part-5-5-3}

![Hình 5.5.1. Chương trình xử lý chuyển phiên bản ảnh đã chọn trên S3 thành mặt nạ phân lớp và các lớp phục vụ đánh giá.](../../../images/5-Workshop/guides/inference-vi.svg)

*Hình 5.5.1. Chương trình xử lý chuyển phiên bản ảnh đã chọn trên S3 thành mặt nạ phân lớp và các lớp phục vụ đánh giá.*

Thao tác ghi có điều kiện trong DynamoDB cấp quyền xử lý công việc. Chương trình đọc đúng phiên bản ảnh từ S3, chuyển sang RGB và đổi kích thước mà vẫn giữ tỷ lệ. Phần đệm lấp đầy khung 256 × 256. Do trình duyệt đã cắt ảnh trước đó, tọa độ trên ảnh gốc có thể khác tọa độ trên lưới kết quả.

Mặt nạ hiển thị lớp địa hình có xác suất cao nhất. Entropy mô tả phân bố xác suất, còn lớp mức lưu ý có tính đến trọng số của từng loại địa hình. Vì vậy, một tảng đá lớn có thể có entropy thấp nhưng điểm lưu ý cao.

## 5.5.4 Vòng đời tác vụ và cách xử lý sự cố {#part-5-5-4}

![Hình 5.5.2. Kết quả có thể xuất hiện trước khi ECS xác nhận tác vụ đã dừng và dispatcher giải phóng lượt xử lý.](../../../images/5-Workshop/guides/task-lifecycle-vi.svg)

*Hình 5.5.2. Kết quả có thể xuất hiện trước khi ECS xác nhận tác vụ đã dừng và dispatcher giải phóng lượt xử lý.*

Khi lượt xử lý ở trạng thái `ARMED`, dispatcher chờ tín hiệu từ hàm giám sát. Lượt chưa sử dụng hết hạn sau 115 giây. Điều kiện chuyển sang `SPENT` ngăn hai lần gọi dispatcher dùng chung một lượt. Khoảng thời gian 12 phút bắt đầu trước lệnh `RunTask`. Ở giây thứ 630, hàm giám sát yêu cầu dừng nếu tác vụ vẫn chạy. Thời điểm gửi yêu cầu có thể khác thời điểm tác vụ thực sự dừng.

Chương trình lưu các tệp và bản kê khai, ghi trạng thái `SUCCEEDED` rồi xác nhận đã xử lý tin nhắn. Sau đó, ECS báo `STOPPED` cho ARN tác vụ mà dispatcher đã ghi nhận. Chỉ khi đó lượt xử lý mới có thể chuyển sang `FINISHED`. Hai mốc này phân biệt thời điểm có kết quả với thời điểm hệ thống sẵn sàng nhận ảnh mới.

| Giai đoạn gặp lỗi | Thông tin liên quan |
|---|---|
| Không có tác vụ sau khi tiếp nhận | Lượt xử lý, tín hiệu giám sát và sự kiện điều phối. |
| Không tải được ảnh container | Bản kê khai ARM64, mã băm, vai trò thực thi và kết nối đến ECR và S3. |
| Nghi thiếu bộ nhớ | Lý do dừng và số liệu bộ nhớ. Riêng mã thoát chưa đủ để kết luận. |
| Không nhận được tin nhắn | URL hàng đợi, khu vực và tin nhắn do tiến trình khác đang giữ. |
| Không ghi được lên S3 | Khóa đối tượng, thao tác yêu cầu, vai trò tác vụ và các tệp đã ghi được. |

Truy vấn ECS dưới đây dùng ARN trong bản ghi điều phối. Tác vụ mới nhất trong cụm có thể thuộc về công việc khác. Việc phản hồi không có thông tin tác vụ chưa đủ để kết luận tác vụ đã kết thúc bình thường.

```sh
aws ecs describe-tasks --region ap-southeast-2 \
  --cluster marstriage-ai-e1-dev --tasks "$TASK_ARN" \
  --query '{tasks:tasks[].{revision:taskDefinitionArn,state:lastStatus,created:createdAt,started:startedAt,stopped:stoppedAt,reason:stoppedReason,exit:containers[].exitCode},failures:failures}'
```

**Tài liệu nền E1.72**

- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
- [services/research_v1/inference/queue_worker.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/queue_worker.py)
