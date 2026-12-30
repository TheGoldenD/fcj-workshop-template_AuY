---
title: "Dọn dẹp và quản lý chi phí"
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
---

**Trong trang này:** [Ước tính](#part-5-8-2) · [Cost Explorer](#part-5-8-3) · [Ngân sách](#part-5-8-4) · [Dọn dẹp](#part-5-8-6) · [Xác minh](#part-5-8-7)

## 5.8.1 Tách chi phí dự án khỏi tổng chi phí tài khoản {#part-5-8-1}

1. Ghi thời điểm bắt đầu và kết thúc lượt chạy, phạm vi tài khoản và khu vực AWS. Dùng cùng kỳ và cùng cách tính chi phí trong Cost Explorer và AWS Budgets.
2. Tách chi phí chạy tác vụ khỏi chi phí lưu trữ, nhật ký, lệnh gọi API và mạng. Ghi rõ dịch vụ dùng chung nào chưa có thẻ dự án.
3. Đối chiếu dự toán với dữ liệu tính phí trong cùng kỳ. Ghi riêng con số trong đề xuất và ngân sách của tài khoản.

**Sau khi worker thoát, còn tài nguyên nào?** Fargate đã dừng container nhưng ECR vẫn giữ image. S3 có thể còn phiên bản cũ, CloudWatch còn lưu nhật ký và Observer có thể vẫn chạy theo lịch. Hãy kiểm tra riêng từng khoản.

## 5.8.2 Ước tính một lượt chạy từ số liệu đo {#part-5-8-2}

| Dịch vụ | Đại lượng cần thu thập |
|---|---|
| Fargate | Nhân giờ tính phí với tổng đơn giá của 2 vCPU và 4 GiB RAM Linux ARM64 tại Sydney. |
| Lambda | Với từng hàm, nhân thời gian giây với số GiB cấp phát rồi tính thêm phí yêu cầu. |
| S3, ECR | Ghi GB-tháng lưu trữ, phiên bản giữ lại và phí yêu cầu tương ứng. |
| API Gateway, SQS, DynamoDB | Đếm cả lượt hỏi tiến độ, thao tác hàng đợi và các lượt đọc ghi bảng. |
| CloudWatch, mạng | Xem lượng log ghi vào, thời gian lưu, đường truyền và tài nguyên mạng đã cấp. |

**Ví dụ tính nhanh.** Giả sử một tác vụ Linux ARM64 tại Sydney dùng 2 vCPU và 4 GiB trong 90 giây tính phí. Thời lượng này bằng 0,025 giờ, tương ứng **0,05 vCPU-giờ** và **0,10 GiB-giờ**. Nhập cấu hình và thời lượng vào [AWS Pricing Calculator](https://calculator.aws/). Khi tính cho lượt của bạn, thay 90 giây bằng khoảng tính phí thực tế. Hai mốc trong nhật ký worker ở mục 5.6 không bao gồm cấp tài nguyên và dừng tác vụ.

## 5.8.3 Đọc Cost Explorer {#part-5-8-3}

Mở **Billing and Cost Management → Cost Explorer**. Xóa bộ lọc cũ, chọn ngày chạy và nhóm chi phí hằng ngày theo dịch vụ. Lưu góc nhìn toàn tài khoản trước. Sau đó tạo góc nhìn thứ hai lọc Sydney và thẻ dự án đã kích hoạt. Kiểm tra khoản tín dụng hoặc tài nguyên dùng chung có giải thích được chênh lệch hay không.

![Chi phí theo ngày trong Cost Explorer từ 30/11 đến 30/12/2026](../../../images/5-Workshop/console/cost-daily.jpg)

*Màn hình này gộp các dịch vụ và dùng bốn bộ lọc. Để kiểm tra tổng hiển thị, hãy nhóm theo **Service**, chọn Sydney rồi rà lại bộ lọc và khoản tín dụng trước khi tính chi phí riêng của dự án.*

## 5.8.4 Kiểm tra cảnh báo ngân sách {#part-5-8-4}

Kiểm tra ngân sách tháng hiện có trước. Trong **Budgets → Create budget**, xem trước ngân sách chi phí tháng cùng phạm vi với báo cáo. So sánh chi phí thực tế với dự báo và xác định người nhận cảnh báo. Cảnh báo không tự dừng tác vụ. Chủ tài khoản sẽ quyết định việc tạo ngân sách và cấu hình thông báo.

![Cả hai ngân sách tháng đều hiển thị mức 100 USD, đã dùng 2,77 USD và dự báo 2,90 USD. Ảnh chưa tách chi phí riêng của MarsTriage AI.](../../../images/5-Workshop/console/budget.jpg)

*Cả hai ngân sách tháng đều hiển thị mức 100 USD, đã dùng 2,77 USD và dự báo 2,90 USD. Ảnh chưa tách chi phí riêng của MarsTriage AI.*

## 5.8.5 Giảm chi phí có thể tránh {#part-5-8-5}

Bắt đầu từ tài nguyên còn lại sau lượt chạy. Liệt kê phiên bản S3 cũ, image ECR không còn được tham chiếu và nhóm nhật ký. Trước khi đề xuất quy tắc vòng đời, hãy xác định digest của image và phiên bản ảnh đầu vào cần để tái tạo kết quả. Thống nhất thời hạn lưu với chủ tài nguyên.

## 5.8.6 Dọn dẹp theo thứ tự phụ thuộc {#part-5-8-6}

1. Trong **Local**, xuất bản hiệu chỉnh và lịch sử. Nhấn **Control+C** để dừng tiến trình bạn đã mở. Không đóng phiên dùng chung.
2. Trên AWS, đối chiếu ARN tác vụ với bản ghi điều phối. Xác nhận ECS đã ghi `STOPPED` và lượt chạy đã chuyển sang `FINISHED` trước khi bàn giao.
3. Kiểm tra tác vụ ECS đang chờ hoặc đang chạy, số thông điệp hiển thị, đang xử lý và trì hoãn ở hàng đợi chính, cùng số tin trong DLQ. Lưu các bản ghi bất thường để đối chiếu.
4. Ghi lại tài nguyên cần giữ và ngày kiểm tra chi phí tiếp theo. Bài thực hành không yêu cầu xóa tài nguyên AWS.

**Dành cho người vận hành:** Khi cần tạm ngưng On-demand, hãy chặn lượt gửi mới trước. Duy trì Dispatcher và Observer cho đến khi mọi tác vụ đang chạy đã dừng. Cùng chủ tài nguyên rà soát các thông điệp còn lại. Cấu hình Terraform dùng `prevent_destroy` cho cả hai hàng đợi. Hãy giữ nguyên cơ chế này.

## 5.8.7 Kiểm tra cuối buổi {#part-5-8-7}

![Lúc 20:41 ngày 30/12/2026 (UTC+7), cụm E1 vẫn Active với 0 tác vụ chạy và 0 tác vụ chờ.](../../../images/5-Workshop/console/ecs-check.jpg)

*Cụm đang hoạt động vẫn có thể không còn tác vụ nào đang chạy. Hãy đối chiếu ARN với mã tác vụ thay vì chỉ dựa vào màn hình tổng quan.*

Đối chiếu [hàng đợi ở mục 5.4](../5.4-s3-sqs/#part-5-4-3) với ảnh ECS trên. Hai ảnh được chụp ở hai thời điểm khác nhau. Khi bàn giao, hãy ghi lại dữ liệu trong cùng một khoảng giờ UTC.

**Ví dụ: cuối phiên E1.72.** Các số liệu thuộc phiên trước, không xác nhận được trạng thái của tác vụ E1.73.

| Sau E1.72 · 30/12/2026 02:45 UTC | Giá trị |
|---|---:|
| ECS RUNNING / PENDING | 0 / 0 |
| SQS visible / in flight / delayed | 0 / 0 / 0 |

Số thông điệp SQS là số liệu gần đúng. Hàng đợi trống chưa đủ để xác nhận bộ tệp đã đầy đủ hoặc không còn phát sinh chi phí.

**Bàn giao:** Ghi bí danh tác vụ, số tệp đã xác minh, thời điểm ECS dừng, trạng thái lượt chạy và số thông điệp trong hàng đợi. Liệt kê tài nguyên giữ lại, người phụ trách và ngày kiểm tra lại hóa đơn. Với mỗi mục còn thiếu, ghi bước tiếp theo và người thực hiện.

**Tài liệu nền E1.72**

- [infra/aws-e1/integration/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/integration/README.md)
