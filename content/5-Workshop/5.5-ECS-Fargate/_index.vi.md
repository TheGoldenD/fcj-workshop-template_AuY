---
title: "Triển khai mô hình AI với Amazon ECS và AWS Fargate"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
aliases: ["/vi/5-workshop/5.5-configure-cloudfront/"]
---

**Trong trang này:** [Dựng image](#part-5-5-3) · [ECR](#part-5-5-4) · [Cấu hình tác vụ](#part-5-5-6) · [Suy luận](#part-5-5-8) · [Vòng đời](#part-5-5-9) · [Lỗi](#part-5-5-10)

## 5.5.1 Đóng gói môi trường suy luận {#part-5-5-1}

Để tái tạo dự đoán, bạn cần đúng trọng số mô hình, bộ giải mã ảnh, mã tiền xử lý và môi trường chạy. Container RC8 đóng gói các thành phần này cùng nhau. Ghi lại digest của image để xác định đúng bản dựng đã xử lý ảnh.

## 5.5.2 Vì sao chọn tác vụ độc lập? {#part-5-5-2}

E1 xử lý từng ảnh một. Với mỗi tác vụ được tiếp nhận, Dispatcher khởi chạy một tác vụ ECS độc lập trên Fargate. Worker xử lý tối đa một thông điệp rồi thoát. Nhờ vậy hệ thống không cần duy trì worker giữa hai lượt, nhưng người dùng phải chờ container khởi động mỗi lần.

**Nếu bạn đang kiểm tra lượt chạy có sẵn**, hãy bỏ qua bước dựng container và chuyển thẳng đến [phần đối chiếu digest trên ECR](#part-5-5-4).

## 5.5.3 Tùy chọn: dựng lại bản RC8 {#part-5-5-3}

Đọc `offline/rc8/Dockerfile` từ trên xuống. Ảnh nền ghim Python 3.13 slim bằng digest. Quá trình dựng kiểm tra ARM64, cài wheel nội bộ kèm kiểm tra mã băm và chạy `pip check`. Sau đó Docker sao chép bundle, metadata triển khai, `aws_job.py` và `queue_worker.py`. Khi container khởi động, chương trình nhận tin chạy với UID 10001. Chế độ ngoại tuyến giúp tránh việc mô hình bị thay đổi do tải lại lúc chạy.

Dùng máy đã chuẩn bị theo `offline/rc8/README.md`. Cần ảnh nền đã lưu, RC7, trọng số riêng, các wheel ARM64 đã khóa phiên bản và dữ liệu kiểm thử. Script dựng chuẩn bị cả những tệp phát sinh trong ngữ cảnh build. Chạy Docker trực tiếp trên bản clone mới sẽ thiếu các đầu vào đó. Nếu đã có bản candidate, bắt đầu từ bước xác minh.

```sh
.venv/bin/python -IB offline/rc8/build.py
sh offline/rc8/validate.sh
.venv/bin/python -IB offline/check_ci.py
```

Ghi thư mục kết quả kiểm thử và kiểm tra bằng `offline/rc8/scan.sh`. Kết quả đạt trên máy cá nhân chỉ chứng minh hành vi ở môi trường đó. Cần đối chiếu thêm bản ghi ECR và định nghĩa tác vụ đã triển khai.

## 5.5.4 Đối chiếu image trên ECR với tác vụ đang chạy {#part-5-5-4}

Tại Sydney, mở **Amazon ECR → Private repositories** và chọn kho suy luận như hình dưới. Bắt đầu từ digest đã ghim trong định nghĩa tác vụ thay vì chọn thẻ mới nhất. Lệnh sau chỉ đọc siêu dữ liệu của image. Trước khi chạy, đặt `RELEASE_TAG` thành thẻ của bản phát hành đã duyệt.

```sh
REPO=marstriage-ai/dev/inference
aws ecr describe-images --region ap-southeast-2 --repository-name "$REPO" --image-ids imageTag="$RELEASE_TAG" --query 'imageDetails[0].imageDigest'
```

Nếu thẻ trỏ đến một chỉ mục đa nền tảng, hãy mở mục Linux/ARM64. So sánh toàn bộ digest của tác vụ với chỉ mục hoặc manifest tương ứng. Một thẻ có thể trỏ đến bản dựng khác về sau.

1. Xác định mô hình `segformer-b0-e1-20261201`. Phân biệt gói mô hình riêng với các gói Lambda ở phần 5.3.
2. Trong ECR, tìm ảnh container của worker đã duyệt. So sánh digest với cấu hình triển khai và kiểm tra kết quả quét của đúng digest đó. Nếu chỉ có tên thẻ, chưa đủ căn cứ để chọn phiên bản.

![Kho ECR marstriage-ai/dev/inference hiển thị ảnh SegFormer-B0 E1 phiên bản RC8, kích thước 385,56 MB.](../../../images/5-Workshop/console/ecr-images.jpg)

*Kho ECR marstriage-ai/dev/inference hiển thị ảnh SegFormer-B0 E1 phiên bản RC8, kích thước 385,56 MB.*

## 5.5.5 Tìm worker trong cụm ECS {#part-5-5-5}

Mỗi **định nghĩa tác vụ** mô tả một phiên bản worker. Một **tác vụ ECS** là một lần chạy phiên bản đó. Vì dịch vụ ECS cố duy trì số tác vụ mong muốn, E1 dùng tác vụ độc lập. Hãy kiểm tra thẻ **Tasks** ngay cả khi thẻ **Services** trống.

Mở **Clusters → marstriage-ai-e1-dev → Tasks** và kiểm tra cả tác vụ đang chạy lẫn đã dừng trong khung giờ cần xem. Với lượt cũ không còn trong danh sách ECS, dùng CloudWatch và thông tin tác vụ đã lưu.

## 5.5.6 Kiểm tra định nghĩa tác vụ {#part-5-5-6}

Trong `integration/worker.tf`, so sánh định nghĩa tác vụ với bảng dưới. Xác nhận vai trò thực thi có thể lấy ảnh và ghi log, còn vai trò tác vụ có quyền xử lý dữ liệu cần thiết.

| Thuộc tính | Giá trị tham chiếu |
|---|---|
| Runtime | AWS Fargate · Linux/ARM64 |
| CPU | 2048 units (2 vCPU) |
| RAM | 4096 MiB (4 GiB) |
| Network | awsvpc |

![Revision 1 của worker E1 dùng Fargate, Linux/ARM64, mạng awsvpc, 2 vCPU và 4 GiB RAM.](../../../images/5-Workshop/console/ecs-definition.jpg)

*Revision 1 của worker E1 dùng Fargate, Linux/ARM64, mạng awsvpc, 2 vCPU và 4 GiB RAM.*

![Trường Image của worker ghim phiên bản bằng SHA-256. Mở chi tiết RC8 trong ECR để đối chiếu toàn bộ mã băm.](../../../images/5-Workshop/console/worker-image.jpg)

*Trường Image của worker ghim phiên bản bằng SHA-256. Mở chi tiết RC8 trong ECR để đối chiếu toàn bộ mã băm.*

Hãy xem giới hạn tài nguyên ở cấp tác vụ. Nếu mục CPU của container hiển thị 0, worker vẫn có thể dùng chung 2 vCPU được cấp cho tác vụ. RC8 đặt hai luồng cho OpenMP và MKL. Khi đánh giá bộ nhớ, hãy so sánh mức sử dụng cao nhất lúc suy luận với 4 GiB được cấp, không phải với kích thước image nén trong ECR.

| Biến | Điều cần kiểm tra trước khi chạy |
|---|---|
| `QUEUE_URL` | Trỏ đúng hàng đợi suy luận E1 tại Sydney. |
| `JOBS_TABLE` | Worker và API cùng đọc một bảng tác vụ. |
| `MAX_MESSAGES=1` | Mỗi lượt chạy xử lý tối đa một thông điệp. |
| `EXPECTED_ACCOUNT_ID` | Tài khoản khớp môi trường phát triển dự kiến. |
| `AWS_EC2_METADATA_DISABLED=true` | SDK bỏ qua tra cứu metadata máy EC2. Ứng dụng nhận quyền qua task role. |

## 5.5.7 Kiểm tra kết nối mạng và vai trò IAM {#part-5-5-7}

Với `awsvpc`, kiểm tra card mạng của tác vụ, VPC, bảng định tuyến subnet và security group. Đối chiếu DNS cùng đường ra tới từng dịch vụ qua route hoặc endpoint thực tế. Tải ảnh thành công từ máy cá nhân chưa chứng minh subnet kết nối được ECR. Worker chủ động nhận tin nên không cần mở cổng web công khai để nhận tác vụ.

Trước lúc tiến trình chạy, **execution role** hỗ trợ tải ảnh và khởi tạo log. Sau khi khởi động, **task role** cấp quyền gọi SQS, S3 và DynamoDB. Đối chiếu dòng khởi động RC8 với `uid=10001`, `NoNewPrivs=1`, `caps=0` và `root=ro`. Các giá trị này mô tả tiến trình trong container. Cần kiểm tra quyền AWS riêng.

## 5.5.8 Kiểm tra từng bước suy luận {#part-5-5-8}

![Worker đổi kích thước ảnh từ S3 rồi chuyển cho SegFormer. Từ điểm từng lớp, worker tạo mặt nạ và bản đồ bất định rồi ghi lên S3.](../../../images/5-Workshop/guides/inference-vi.svg)

*Hình 5.5.1. Mặt nạ thể hiện lớp có xác suất cao nhất tại từng điểm ảnh. Điểm rà soát được tính từ nhóm điểm ảnh có entropy gốc cao nhất.*

1. Đối chiếu mã tác vụ trong SQS với bản ghi DynamoDB. Kiểm tra bước nhận quyền xử lý có điều kiện và phiên bản ảnh mà worker đọc từ S3.
2. Mở `bundle/predict.py` và tìm bước chuyển sang RGB. Worker giữ nguyên tỷ lệ ảnh rồi thêm vùng đệm để tạo khung 256 × 256. Trình duyệt đã cắt ảnh trước bước này.
3. So sánh mặt nạ với bản đồ entropy. Mặt nạ cho biết lớp mô hình đã chọn. Entropy cho biết vùng nào có nhiều lớp cạnh tranh.
4. Kiểm tra 13 tệp và bản kê `completed.json` trên S3. Xác nhận worker ghi `SUCCEEDED` trước khi xóa thông điệp SQS. [Mục 5.7](../5.7-system-integration-and-testing/#part-5-7-4) hướng dẫn cách đọc từng tệp.

### Ví dụ · Vì sao hai bản đồ có thể khác nhau?

Một điểm ảnh mang nhãn **đá lớn** có thể có entropy thấp nhưng điểm lưu ý địa hình cao. Mô hình có thể rất chắc chắn về lớp dự đoán trong khi cấu hình lại gán trọng số cao cho lớp đó. Hãy dùng entropy gốc để chọn ảnh cần rà soát và lớp phủ để kiểm tra đường biên.

## 5.5.9 Lần theo một lượt On-demand {#part-5-5-9}

![Dispatcher khởi chạy và xác minh tác vụ ECS đã dừng. Observer giám sát thời hạn và có thể yêu cầu dừng.](../../../images/5-Workshop/guides/task-lifecycle-vi.svg)

*Hình 5.5.2. Đường nét đứt mô tả cơ chế giám sát độc lập. Dispatcher đối chiếu ARN của tác vụ trước khi giải phóng lượt chạy.*

Khi lượt chạy ở trạng thái `ARMED`, Dispatcher chờ tín hiệu từ Observer. Lượt giữ chỗ chưa sử dụng hết hạn sau 115 giây. Phép chuyển có điều kiện sang `SPENT` chỉ cho phép một lần gọi Dispatcher sử dụng lượt này. Nếu chưa nhận được xác nhận khởi chạy, hãy kiểm tra bản ghi tác vụ ban đầu trước khi cân nhắc chạy lại.

1. Kiểm tra đường mạng từ subnet của worker đến ECR, S3, SQS, DynamoDB và CloudWatch Logs. Nếu tác vụ dừng trước khi chạy, đọc lý do dừng và kiểm tra quyền tải container.
2. Với E1.73 On-demand, để Dispatcher gọi `RunTask`. Không khởi chạy thêm bản sao thủ công. Theo dõi trạng thái ECS từ PENDING đến RUNNING rồi STOPPED.
3. Đối chiếu mã thoát container, trạng thái ứng dụng và kết quả S3. Worker nhận mã qua SQS, đọc ảnh, chạy mô hình rồi lưu kết quả. Chỉ xác nhận thành công khi bản ghi là `SUCCEEDED` và bộ tệp khớp như phần 5.7.

**Kiểm tra hai kết quả riêng biệt.** `SUCCEEDED` cho biết worker đã lưu kết quả. `STOPPED` cho biết tác vụ ECS đã dừng. Dispatcher chỉ ghi `FINISHED` cho lượt chạy sau khi xác nhận đúng tác vụ đã dừng. Hệ thống bắt đầu tính giới hạn 12 phút trước lệnh `RunTask`. Ở giây thứ 630, Observer yêu cầu dừng nếu tác vụ vẫn đang chạy. Hãy ghi thời điểm dừng thực tế.

## 5.5.10 Khoanh vùng lỗi từ bước thành công cuối {#part-5-5-10}

| Hiện tượng | Bằng chứng cần thu thập |
|---|---|
| Đã tải ảnh nhưng chưa có task | Đối chiếu tiếp nhận, tín hiệu giám sát và log Dispatcher trước khi tìm lỗi mô hình. |
| Không tải được ảnh container | Kiểm tra manifest ARM64, digest, execution role và đường mạng đến ECR, S3. |
| Nghi thiếu RAM | Ghi lý do dừng, mã thoát và số liệu bộ nhớ nếu có. Riêng mã thoát chưa đủ kết luận. |
| Không nhận tin | Kiểm tra URL hàng đợi, khu vực, số tin hiển thị và khả năng một tiến trình khác đã nhận tin. |
| Bị từ chối ghi S3 | Đối chiếu khóa, thao tác ghi với task role và bucket policy. Giữ tệp đã ghi để điều tra. |

### Thực hành · Dựng lại diễn biến của tác vụ gần nhất

Dùng đúng ARN tác vụ trong bản ghi điều phối. Một cluster có thể có nhiều lượt ngắn cách nhau vài phút. Nếu chỉ lấy dòng mới nhất, bạn có thể gán nhầm mã thoát cho tác vụ đang kiểm tra.

```sh
aws ecs describe-tasks --region ap-southeast-2 \
  --cluster marstriage-ai-e1-dev --tasks "$TASK_ARN" \
  --query '{tasks:tasks[].{revision:taskDefinitionArn,state:lastStatus,created:createdAt,started:startedAt,stopped:stoppedAt,reason:stoppedReason,exit:containers[].exitCode},failures:failures}'
```

Đọc `failures` trước. Danh sách task trống chưa chứng minh tác vụ đã dừng bình thường. Khi có bản ghi, đối chiếu phiên bản rồi đọc lần lượt từng mốc. Nếu thiếu thời điểm bắt đầu, ưu tiên kiểm tra quá trình cấp tài nguyên. Nếu tiến trình đã chạy và thoát với mã 0, vẫn cần kiểm tra số tin trong lô. Worker có thể kết thúc khi chưa nhận được tin dự kiến.

**Tài liệu nền E1.72**

- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
- [services/research_v1/inference/queue_worker.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/inference/queue_worker.py)
