---
title: "Cấu hình giám sát bằng Amazon CloudWatch"
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

**Trong trang này:** [Nhóm nhật ký](#part-5-6-2) · [Truy vấn](#part-5-6-3) · [Chỉ số](#part-5-6-4) · [Cảnh báo](#part-5-6-6) · [Lượt chạy bận](#part-5-6-7)

## 5.6.1 Truy tìm kết quả bị thiếu {#part-5-6-1}

Người dùng đã tải ảnh lên nhưng chưa thấy kết quả. Hãy bắt đầu từ mã tác vụ và thời điểm gửi. Dùng **chỉ số** để xác định khoảng thời gian, **nhật ký** để lần theo yêu cầu và **bản ghi tác vụ** để kiểm tra trạng thái đã lưu. Chưa gửi lại ảnh trong lúc kiểm tra.

![Kiểm tra API, Dispatcher, tác vụ ECS, nhật ký worker, trạng thái DynamoDB và bản kê S3 của cùng một mã tác vụ.](../../../images/5-Workshop/guides/trace-results-vi.svg)

*Hình 5.6.1. Mũi tên chỉ thứ tự kiểm tra, không phải luồng gọi dịch vụ. Nếu thiếu bản ghi, hãy đối chiếu thời gian và mã định danh trước khi sang bước tiếp theo.*

## 5.6.2 Chọn nhóm và luồng nhật ký {#part-5-6-2}

1. Chọn khu vực Sydney, mở **CloudWatch → Logs → Log groups** và đặt khoảng thời gian theo UTC. Giữ mã tác vụ trong ghi chú nội bộ. Dùng cùng một bí danh khi chia sẻ ảnh chụp.
2. Tìm nhóm nhật ký Review API, Dispatcher, Observer (`deadline`) và worker. Đối chiếu luồng nhật ký worker với mã tác vụ ECS do Dispatcher ghi lại. Trong ví dụ này, nhật ký worker và Observer được giữ 7 ngày, còn nhật ký API và Dispatcher được giữ 14 ngày.

![Thời hạn lưu nhật ký CloudWatch](../../../images/5-Workshop/console/log-groups.jpg)

*Kiểm tra thời hạn lưu trước khi kết luận yêu cầu thất bại vì không tìm thấy nhật ký.*

![Các luồng nhật ký worker theo UTC](../../../images/5-Workshop/console/worker-streams.jpg)

*Với lượt mẫu, mở luồng worker có sự kiện cuối lúc 09:16:51 UTC. Với lượt mới, tìm theo mã tác vụ ECS thay vì chọn luồng mới nhất.*

![Sự kiện thành công và tổng kết của worker](../../../images/5-Workshop/console/worker-events.jpg)

*Worker ghi “Job succeeded” và báo đã nhận một thông điệp. Hãy kiểm tra thêm bản kê để xác nhận trình duyệt có thể tải đủ kết quả.*

## 5.6.3 Tìm tác vụ và kiểm tra các lần thử lại {#part-5-6-3}

Trong **Logs Insights**, chọn các nhóm nhật ký liên quan rồi thay `JOB_ID_HERE` bằng mã thật trong phiên làm việc riêng. Đọc từ sự kiện đầu tiên và ghi bước cuối cùng có thể xác nhận.

```text
fields @timestamp, @logStream, @message
| filter strcontains(@message, "JOB_ID_HERE")
| sort @timestamp asc
| limit 100
```

Nếu không có kết quả, kiểm tra khu vực, múi giờ và thời hạn lưu. Mở luồng nhật ký của tác vụ mà không lọc theo mã. Lỗi khởi động có thể xảy ra trước khi worker biết mã tác vụ. Truy vấn sau đếm **dòng nhật ký** theo luồng, loại sự kiện và khoảng 5 phút. Một tác vụ có thể sinh nhiều dòng khi thử lại.

```text
fields @timestamp, @logStream, @message
| parse @message /(?<eventType>Job succeeded|Job failed|Job attempt failed|ERROR|Exception)/
| filter ispresent(eventType)
| stats count(*) as events by bin(5m), @logStream, eventType
```

## 5.6.4 Đối chiếu chỉ số Lambda và hàng đợi {#part-5-6-4}

1. Trong **Metrics → Lambda**, chọn một hàm. So sánh tổng `Errors`, tổng `Throttles` và thời lượng trung bình `Duration` trong cùng khoảng thời gian.
2. Trong **SQS**, xem `ApproximateAgeOfOldestMessage` và số thông điệp hiển thị trong DLQ. Nếu số tin tồn tăng, hãy kiểm tra xem Dispatcher gặp lỗi hay tác vụ dừng trước khi nhận tin.
3. Đối chiếu các mốc thời gian của cùng một mã tác vụ trong nhật ký API, Dispatcher, Observer và worker. Lời gọi Lambda thành công chưa đủ để xác nhận worker đã lưu kết quả.

![Số lần gọi và thời lượng của Dispatcher](../../../images/5-Workshop/console/dispatcher.jpg)

*Dispatcher chờ ECS nên thời lượng của hàm bao gồm cả thời gian ngoài bước chạy mô hình.*

![Số lần gọi Observer theo lịch trong CloudWatch](../../../images/5-Workshop/console/deadline.jpg)

*Hàm `deadline` chạy theo lịch ngay cả khi không có ảnh chờ xử lý. Số lần gọi hàm không cho biết số ảnh đã xử lý.*

## 5.6.5 Đọc số liệu của hai khoảng giám sát {#part-5-6-5}

| Lambda | Lượt gọi | Thời lượng trung bình | Lỗi | Bị giới hạn |
|---|---:|---:|---:|---:|
| Dispatcher | 5 | 71.461 s | 0 | 0 |
| Deadline | 179 | 430 ms | 0 | 0 |

Hai ảnh chụp có khoảng thời gian khác nhau. Hãy đọc từng dòng riêng. Hàm Lambda có thể trả về thông báo bận mà không ghi nhận lỗi thực thi. Để đo thời gian người dùng chờ, hãy dùng các mốc trên trình duyệt ở [mục 5.7](../5.7-system-integration-and-testing/#part-5-7-7).

## 5.6.6 Thiết kế cảnh báo {#part-5-6-6}

**Thực hành tùy chọn:** Trong **CloudWatch → Alarms → Create alarm**, xem trước một chỉ số và ghi tài nguyên, phép thống kê, kỳ đánh giá cùng người nhận dự kiến. Các ví dụ sau là gợi ý. Bạn không cần tạo cảnh báo thật.

- Lambda `Errors` và `Throttles` — xem tổng theo từng hàm. Có thể bắt đầu bằng cảnh báo khi phát sinh một lỗi trong buổi demo.
- Hàng đợi chính — so tuổi tin cũ nhất với thời gian điều phối thông thường. Với DLQ, kiểm tra ngay khi thấy tin.
- Deadline — tạo tín hiệu riêng khi chưa xác nhận dừng và thử đường thông báo bằng sự kiện kiểm soát. Ghi rõ ai phụ trách đối chiếu tác vụ.

## 5.6.7 Kiểm tra vì sao đã có kết quả mà hệ thống vẫn bận {#part-5-6-7}

Trong lượt **E1.73** đã lưu, RC8 hoàn tất kiểm tra khởi động lúc 09:16:45.861 UTC. Worker ghi nhận thành công lúc 09:16:51.859 UTC. Hai mốc cách nhau **5,998 giây**. Khoảng này gồm các thao tác của worker giữa hai dòng nhật ký, không gồm thời gian cấp tài nguyên hay dừng tác vụ. Không dùng con số này làm thời gian suy luận thuần túy.

**Thử chẩn đoán.** Người dùng đã thấy kết quả nhưng lần gửi tiếp theo vẫn báo bận. Đối chiếu mã tác vụ với ARN của tác vụ ECS. So sánh thời điểm worker báo thành công, thời điểm ECS ghi `STOPPED` và lúc lượt chạy chuyển sang `FINISHED`. Độ trễ ngắn giữa các mốc là bình thường. Nếu tác vụ đã dừng mà lượt chạy vẫn là `SPENT`, hãy giữ cả hai bản ghi và báo người vận hành đối soát.

Khi bàn giao, ghi khoảng thời gian UTC, bí danh tác vụ, bước cuối thành công, tín hiệu đầu tiên còn thiếu và phép kiểm tra chỉ đọc tiếp theo. Loại bỏ token, URL ký sẵn và thông tin nhận dạng cá nhân khỏi ảnh chụp chia sẻ.

**Tài liệu nền E1.72**

- [infra/aws-e1/logging.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/logging.tf)
- [infra/aws-e1/integration/worker.tf](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/worker.tf)
