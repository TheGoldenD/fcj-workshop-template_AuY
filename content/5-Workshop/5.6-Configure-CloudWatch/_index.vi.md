---
title: "Giám sát bằng Amazon CloudWatch"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

Giao diện, chương trình xử lý và dispatcher ghi nhận các mốc khác nhau. Nhật ký CloudWatch cho biết khi nào chương trình lưu dự đoán. Bản ghi tác vụ ECS và lượt xử lý trong DynamoDB giải thích khi nào hệ thống có thể nhận yêu cầu tiếp theo.

[Nhật ký](#part-5-6-1) · [Chỉ số và cảnh báo](#part-5-6-2) · [Hệ thống báo bận](#part-5-6-3)

## 5.6.1 Lịch sử công việc trong CloudWatch Logs {#part-5-6-1}

API, dispatcher và chương trình xử lý dùng chung mã công việc. Dispatcher còn ghi mã tác vụ ECS. Mã này giúp liên kết các sự kiện khởi động với công việc ngay cả trước khi chương trình nhận tin nhắn từ SQS. Các mốc dưới đây dùng giờ UTC.

![Mã công việc và ARN tác vụ liên kết nhật ký với các bản ghi kết quả.](../../../images/5-Workshop/guides/trace-results-vi.svg)

*Hình 5.6.1. Mã công việc và ARN của tác vụ liên kết yêu cầu API với nhật ký của worker, bản ghi DynamoDB và bản kê kết quả trên S3. Mũi tên thể hiện cách đối chiếu các bản ghi, không phải thứ tự gọi dịch vụ.*

![Nhật ký của chương trình xử lý và hàm giám sát được lưu bảy ngày. Nhật ký API và dispatcher được lưu mười bốn ngày.](../../../images/5-Workshop/console/log-groups.jpg)

*Nhật ký của chương trình xử lý và hàm giám sát được lưu bảy ngày. Nhật ký API và dispatcher được lưu mười bốn ngày.*

![Luồng nhật ký của lần chạy được ghi nhận kết thúc lúc 09:16:51 UTC. Mã tác vụ giúp phân biệt với các lần chạy gần đó.](../../../images/5-Workshop/console/worker-streams.jpg)

*Luồng nhật ký của lần chạy được ghi nhận kết thúc lúc 09:16:51 UTC. Mã tác vụ giúp phân biệt với các lần chạy gần đó.*

![Nhật ký ghi nhận một công việc thành công và một tin nhắn trong đợt xử lý. Tệp nén là bằng chứng riêng về kết quả mà người dùng nhận được.](../../../images/5-Workshop/console/worker-events.jpg)

*Nhật ký ghi nhận một công việc thành công và một tin nhắn trong đợt xử lý. Tệp nén là bằng chứng riêng về kết quả mà người dùng nhận được.*

Truy vấn Logs Insights đầu tiên sắp xếp các sự kiện của cùng một công việc theo thời gian. Lỗi khởi động trước khi nhận tin nhắn có thể chỉ xuất hiện trong luồng nhật ký của tác vụ.

```text
fields @timestamp, @logStream, @message
| filter strcontains(@message, "JOB_ID_HERE")
| sort @timestamp asc
| limit 100
```

Truy vấn thứ hai đếm số dòng nhật ký phù hợp theo từng khoảng năm phút. Một công việc có thể tạo nhiều dòng, nhất là khi có lần thử lại.

```text
fields @timestamp, @logStream, @message
| parse @message /(?<eventType>Job succeeded|Job failed|Job attempt failed|ERROR|Exception)/
| filter ispresent(eventType)
| stats count(*) as events by bin(5m), @logStream, eventType
```

## 5.6.2 Số liệu ghi nhận và đề xuất cảnh báo {#part-5-6-2}

Dispatcher chờ tác vụ ECS nên thời lượng của hàm bao gồm cả thời gian ngoài quá trình dự đoán. Hàm giám sát chạy mỗi phút khi chế độ On-demand hoạt động, kể cả khi hàng đợi trống. Số lần gọi hàm này không phản ánh số ảnh đã phân tích.

![Thời lượng của dispatcher bao gồm cả thời gian chờ ECS.](../../../images/5-Workshop/console/dispatcher.jpg)

*Thời lượng của dispatcher bao gồm cả thời gian chờ ECS.*

![Hàm giám sát chạy theo lịch, độc lập với số yêu cầu mới.](../../../images/5-Workshop/console/deadline.jpg)

*Hàm giám sát chạy theo lịch, độc lập với số yêu cầu mới.*

| Lambda | Lượt gọi | Thời lượng trung bình | Lỗi | Bị giới hạn |
|---|---:|---:|---:|---:|
| Dispatcher | 5 | 71.461 s | 0 | 0 |
| Deadline | 179 | 430 ms | 0 | 0 |

Hai ảnh chụp tương ứng với hai khoảng thời gian khác nhau. Trong khoảng thời gian của từng ảnh, cả hai hàm đều không ghi nhận lỗi hoặc bị giới hạn lượt gọi. Một lần gọi hàm bình thường vẫn có thể trả về trạng thái bận, nên các số liệu này chưa chứng minh mọi yêu cầu đều thành công.

**Đề xuất cảnh báo.** Hai chỉ số `Errors` và `Throttles` của Lambda giúp phát hiện lỗi ở từng hàm. Tuổi của tin nhắn cũ nhất trong SQS phản ánh độ trễ, còn tin nhắn hiển thị trong DLQ cho thấy có vấn đề khi chuyển giao. Tín hiệu riêng cho trường hợp chưa xác nhận dừng tác vụ sẽ phát hiện tình huống đã có kết quả nhưng lượt xử lý vẫn bận. Hồ sơ hiện có chưa xác nhận việc triển khai các cảnh báo này.

## 5.6.3 Thời điểm có kết quả và thời điểm giải phóng lượt xử lý {#part-5-6-3}

Chương trình ghi nhận thành công trước khi ECS báo `STOPPED` và dispatcher ghi `FINISHED`. Khoảng trễ ngắn phù hợp với quá trình tắt thông thường. Nếu lượt xử lý vẫn ở `SPENT` sau khi tác vụ tương ứng đã dừng thì dispatcher chưa cập nhật xong hai bản ghi.

Trong lượt **E1.73** đã lưu, RC8 hoàn tất kiểm tra khởi động lúc 09:16:45.861 UTC. Worker ghi nhận thành công lúc 09:16:51.859 UTC. Hai mốc cách nhau **5,998 giây**. Khoảng này gồm các thao tác của worker giữa hai dòng nhật ký, không gồm thời gian cấp tài nguyên hay dừng tác vụ. Không dùng con số này làm thời gian suy luận thuần túy.

**Tài liệu nền E1.72**

- [infra/aws-e1/logging.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/logging.tf)
- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
