---
title: "Bản đề xuất"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# MarsTriage AI
## Phân vùng địa hình sao Hỏa có xét đến độ bất định trên AWS

![Ảnh minh họa địa hình sao Hỏa](../../images/2-Proposal/mars-triage-terrain.jpg)

*Nguồn ảnh: NASA/JPL-Caltech — Martian Terrain as Viewed in AI4Mars.*

### 1. Tóm tắt điều hành

MarsTriage AI là đề xuất dự án nhóm kết hợp thị giác máy tính, hạ tầng AWS và AI đáng tin cậy. Dự án hướng đến phân tích ảnh rover Sao Hỏa bằng semantic segmentation, đánh giá độ bất định của dự đoán và đánh dấu các trường hợp khó cần con người kiểm tra. Dashboard sẽ hiển thị kết quả phân vùng, bản đồ độ bất định, đề xuất review và bằng chứng xử lý.

Dự án dự kiến sử dụng bộ dữ liệu NASA AI4MARS, khởi đầu với khoảng 1.000–2.000 ảnh. Sản phẩm chính là demo end-to-end có kết quả đánh giá mô hình thực tế và quy trình triển khai cloud có thể tái lập. Đây là bản đề xuất ban đầu, không phải báo cáo xác nhận kết quả đã hoàn thành.

### 2. Phát biểu vấn đề

#### Vấn đề hiện tại

Mô hình phân vùng có thể nhận diện soil, bedrock, sand và big rock, nhưng ảnh khó, vùng bị che khuất hoặc điều kiện thị giác thay đổi có thể làm dự đoán kém ổn định. Hệ thống chỉ hiển thị kết quả cuối dễ che khuất độ bất định và tạo sự tin tưởng quá mức.

#### Giải pháp

MarsTriage AI sẽ tạo segmentation mask, uncertainty map và đề xuất có thể giải thích về việc tự động chấp nhận dự đoán hay yêu cầu con người kiểm tra. Bản ghi review sẽ tách biệt với nhãn ground truth gốc.

Câu hỏi nghiên cứu chính: **Liệu cơ chế review dựa trên độ bất định có giảm số dự đoán sai được tự động chấp nhận mà không chuyển quá nhiều ảnh cho con người kiểm tra hay không?**

#### Lợi ích và tỷ suất hoàn vốn (ROI)

Quy trình đề xuất có thể hỗ trợ người review ưu tiên ảnh khó, tăng khả năng truy xuất nguồn gốc và đo lường sự đánh đổi giữa chất lượng dự đoán và khối lượng review. Dự án cũng tạo cơ hội thực hành thị giác máy tính trên AWS và quy trình kỹ thuật có thể tái lập. ROI tài chính chưa được định lượng trong đề xuất ban đầu, phụ thuộc vào chi phí xử lý và công sức review thực tế.

### 3. Kiến trúc giải pháp

Kiến trúc dự kiến hoạt động theo hướng sự kiện. Dashboard yêu cầu quyền upload thông qua API Gateway và Lambda. Ảnh được đưa lên S3 sẽ kích hoạt quy trình điều phối, tiền xử lý và gọi container inference. Kết quả và metadata được lưu để truy xuất và hiển thị trên dashboard.

**Sơ đồ kiến trúc đề xuất**

{{< mermaid >}}
graph TD
    U[Web Dashboard] --> A[API Gateway + Lambda]
    A --> S[Amazon S3 - Input]
    S --> E[EventBridge]
    E --> W[Step Functions]
    W --> P[Lambda Preprocessing]
    P --> I[Lambda Container or ECS Fargate Inference]
    I --> R[Amazon S3 - Results]
    I --> D[DynamoDB - Job and Review Metadata]
    R --> A
    D --> A
    A --> U
    W --> C[CloudWatch Monitoring]
    I --> C
{{< /mermaid >}}


#### Các dịch vụ AWS sử dụng

| Dịch vụ | Mục đích dự kiến |
|---|---|
| Amazon API Gateway và AWS Lambda | Cấp quyền upload, tạo job và cung cấp API truy vấn kết quả. |
| Amazon S3 | Lưu ảnh gốc, segmentation mask và dữ liệu độ bất định. |
| Amazon EventBridge và AWS Step Functions | Điều phối sự kiện xử lý và trạng thái workflow. |
| AWS Lambda container hoặc Amazon ECS trên AWS Fargate | Thực hiện inference; lựa chọn runtime thông qua benchmark. |
| Amazon DynamoDB | Lưu trạng thái job, phiên bản model, metadata kết quả và bản ghi review. |
| Amazon ECR | Lưu container image theo phiên bản. |
| Amazon CloudWatch | Thu thập log, metric và theo dõi lỗi, độ trễ. |
| AWS IAM | Thực thi quyền tối thiểu và hỗ trợ CI/CD an toàn. |
| Amazon Bedrock (tùy chọn) | Hỗ trợ diễn giải có căn cứ nếu MVP ổn định và ngân sách cho phép. |

#### Thiết kế thành phần

- **Tiếp nhận ảnh:** kiểm tra tệp tải lên và sử dụng S3 riêng tư với presigned URL.
- **Phân vùng và độ bất định:** tạo dự đoán địa hình theo pixel và điểm hoặc bản đồ độ bất định.
- **Quy trình review:** xác lập ngưỡng trên validation set; phân biệt tự động chấp nhận với trường hợp cần review.
- **Dashboard:** hiển thị ảnh gốc, mask, heatmap, trạng thái job, phiên bản model và thời gian inference.
- **Vận hành:** lưu bằng chứng xử lý, giám sát lỗi và sử dụng tài nguyên theo nhu cầu khi phù hợp.

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai

1. Kiểm tra bộ dữ liệu NASA AI4MARS, giấy phép và chọn subset có nhãn.
2. Chuẩn bị cặp ảnh/mask, tách riêng train, validation và test set.
3. Huấn luyện mô hình phân vùng baseline, đánh giá và xác lập ngưỡng review trên validation set.
4. Xây dựng pipeline AWS từ upload, tiền xử lý, inference đến lưu kết quả.
5. Xây dựng dashboard, thiết lập CI, đóng gói container và hướng dẫn triển khai.
6. Kiểm thử toàn bộ pipeline, đo hiệu năng, viết hướng dẫn workshop và quy trình cleanup.

#### Yêu cầu kỹ thuật

- **Dữ liệu:** khởi đầu với khoảng 1.000–2.000 ảnh; ưu tiên một rover và ảnh có nhãn đầy đủ. Bỏ qua pixel không có nhãn khi đánh giá.
- **Mô hình:** semantic segmentation baseline, độ bất định theo pixel và cơ chế quyết định review. AI4MARS không có sẵn nhãn cần con người review.
- **Đánh giá:** IoU từng lớp, mIoU, precision/recall và confusion matrix; tỷ lệ chuyển review, calibration và lỗi còn lại trong các dự đoán được chấp nhận. Không dùng test set để chọn ngưỡng.
- **Cloud và bảo mật:** S3 riêng tư, presigned upload, IAM least privilege, không hard-code credential và giám sát job.
- **DevOps:** GitHub Actions chạy lint, pytest và Docker build; lưu image theo commit SHA trên ECR. CD dự kiến có approval, smoke test và rollback; đề xuất sử dụng Terraform hoặc AWS CDK cùng OIDC và IAM Role.
- **Phạm vi MVP:** kiểm tra dataset, segmentation, uncertainty scoring, AWS inference, dashboard, CloudWatch, CI, ECR image và demo. Full review queue, risk–coverage, calibration mở rộng, CD tự động và Bedrock là mục tiêu bổ sung.
- **Ngoài phạm vi:** điều hướng rover thực tế, video thời gian thực, huấn luyện liên tục, production SLA và hỗ trợ mọi rover ngay từ đầu.

### 5. Lộ trình và cột mốc

Các mốc dự kiến trong bản đề xuất ban đầu:

| Thời gian dự kiến (2026) | Kết quả cần hoàn thành |
|---|---|
| 06–12/11 | Kiểm tra dataset, thống nhất đề xuất, kiến trúc và phạm vi AWS. |
| 13–22/11 | Segmentation baseline, đánh giá và uncertainty scoring. |
| 23/11–02/12 | AWS ingestion, inference, giám sát và ECR. |
| 03–09/12 | Dashboard, CI/CD, smoke test, benchmark và rà soát chi phí. |
| 10–15/12 | Demo, ảnh minh chứng, hướng dẫn workshop, cleanup và báo cáo. |

Đây là mốc kế hoạch của đề xuất ban đầu, không phải ngày hoàn thành đã được xác minh.

### 6. Ước tính ngân sách

Bản đề xuất ban đầu chưa cung cấp Region chính thức, lưu lượng dự kiến hoặc tổng chi phí từ AWS Pricing Calculator. Nhóm sẽ xác định ngân sách tối đa và tính chi phí theo cấu hình được chọn trước khi triển khai.

| Hạng mục | Căn cứ ước tính dự kiến |
|---|---|
| S3 | Dung lượng ảnh, kết quả, request và truyền dữ liệu. |
| API Gateway và Lambda | Lượng API, bộ nhớ và thời gian chạy function. |
| EventBridge và Step Functions | Số sự kiện và số lần chuyển trạng thái workflow. |
| Lambda container hoặc ECS Fargate | Workload inference, bộ nhớ, CPU và thời gian xử lý mỗi ảnh. |
| DynamoDB | Bản ghi job/review, request đọc ghi và lưu trữ. |
| ECR và CloudWatch | Lưu container image, log, metric và thời gian lưu giữ. |
| Bedrock (tùy chọn) | Request hoặc token của model nếu kích hoạt. |
| **Tổng chi phí ước tính mỗi tháng** | **Chờ ước tính AWS Pricing Calculator.** |

Ưu tiên inference theo nhu cầu, giới hạn dung lượng dataset tải lên, chính sách lưu giữ và giám sát ngân sách. Chi phí thực tế sẽ được ghi nhận trong quá trình kiểm thử; giá ước tính không phải hóa đơn thực tế.

[AWS Pricing Calculator](https://calculator.aws/)

### 7. Đánh giá rủi ro

| Rủi ro | Biện pháp giảm thiểu |
|---|---|
| Chất lượng dữ liệu hạn chế hoặc nhãn không hợp lệ | Kiểm tra dataset, tách tập dữ liệu rõ ràng và bỏ qua pixel không có nhãn. |
| Dự đoán quá tự tin | Hiệu chỉnh ngưỡng review và đánh giá lỗi trên tập test độc lập. |
| Khối lượng human review quá lớn | Đo tỷ lệ chuyển review và sự đánh đổi giữa chất lượng và độ bao phủ. |
| Lỗi inference hoặc hạ tầng | Benchmark runtime, giám sát lỗi, retry có kiểm soát và lưu trạng thái job. |
| Truy cập dữ liệu trái phép | IAM least privilege, S3 riêng tư và tránh credential dài hạn. |
| Vượt ngân sách | Chốt ngân sách, theo dõi mức sử dụng và cleanup tài nguyên không dùng. |
| Thiếu thời gian hoặc mở rộng phạm vi | Ưu tiên MVP; hoãn Bedrock, đánh giá nâng cao và chức năng review mở rộng. |

**Kế hoạch dự phòng:** nếu inference trên cloud không phù hợp với ngân sách hoặc tiến độ, thử runtime thay thế, giữ baseline local và thu hẹp demo thay vì tuyên bố có kết quả cloud chưa được xác minh.

### 8. Kết quả kỳ vọng

#### Cải tiến kỹ thuật

- Mô hình phân vùng baseline có thể tái lập và đánh giá trên test set độc lập.
- Cơ chế đề xuất tự động chấp nhận hoặc human review dựa trên độ bất định.
- Demo AWS hoàn chỉnh từ upload ảnh đến hiển thị kết quả với metadata job và bằng chứng giám sát.
- Tài liệu triển khai, kiểm chứng và cleanup cùng CI và container theo phiên bản.

#### Giá trị dài hạn

Dự án tạo nền tảng nghiên cứu độ tin cậy của mô hình, so sánh chiến lược review và mở rộng sang dữ liệu rover khác. Đồng thời, nhóm có tài liệu workshop và quy trình cloud có thể tái sử dụng. Hệ thống là demo nghiên cứu, không phải công cụ điều hướng rover hoặc hệ thống được chứng nhận an toàn.

**Nguồn dữ liệu:** [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars). Đề xuất ban đầu ghi nhận khoảng 35.000 ảnh và 326.000 nhãn đóng góp từ cộng đồng; cần xác minh phiên bản và giấy phép trước khi sử dụng.
