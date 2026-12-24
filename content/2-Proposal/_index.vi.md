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

Giải pháp đề xuất áp dụng kiến trúc hướng sự kiện trên AWS để upload ảnh lớn và inference kéo dài không làm chặn API tương tác với người dùng. Thiết kế giữ EventBridge và Step Functions từ đề xuất ban đầu, đồng thời bổ sung Cognito, kiểm soát quyền sở hữu job và xử lý lỗi có kiểm soát. Region AWS và phương thức hosting frontend vẫn cần được chốt.

**Sơ đồ kiến trúc**

![Kiến trúc AWS đề xuất cho MARSTRIAGE-AI](../../images/2-Proposal/mars-triage-aws-architecture.png)

*Sơ đồ kiến trúc đề xuất sử dụng biểu tượng dịch vụ AWS, không phải danh sách tài nguyên đã triển khai. Mũi tên liền thể hiện yêu cầu, dữ liệu hoặc thứ tự workflow; mũi tên nét đứt thể hiện đường kiểm soát, truy cập hoặc xử lý lỗi.*

#### Quy trình hoạt động end-to-end

![Quy trình hoạt động end-to-end đề xuất](../../images/2-Proposal/mars-triage-end-to-end-workflow.png)

*Hình: Quy trình đề xuất từ xác thực và tải ảnh đến kết quả inference và kiểm tra bởi con người.*

1. Người dùng đăng nhập thông qua Amazon Cognito user pool.
2. Dashboard gọi API Gateway qua HTTPS với access token. JWT authorizer xác thực token; API Lambda kiểm tra quyền sở hữu job, tạo bản ghi job trên DynamoDB và trả về job ID cùng URL upload S3 có thời hạn ngắn.
3. Trình duyệt upload ảnh được phép trực tiếp vào input bucket riêng tư qua presigned URL; dữ liệu ảnh không đi qua API Gateway.
4. Sự kiện S3 Object Created được lọc bởi EventBridge rule giới hạn theo input bucket và prefix cho phép.
5. EventBridge khởi chạy AWS Step Functions Standard workflow. Workflow kiểm tra job ID/định danh object và cập nhật trạng thái có điều kiện để tránh xử lý trùng lặp.
6. Lambda thuộc bước tiền xử lý kiểm tra tệp thực tế, chuẩn bị dữ liệu inference và lưu dữ liệu trung gian trên S3 khi cần.
7. Step Functions sử dụng tích hợp RunTask đồng bộ để khởi chạy ECS task trên AWS Fargate và chờ hoàn thành. Task lấy image đã được quản lý phiên bản từ ECR và đọc dữ liệu S3 được cấp quyền. Lambda container vẫn là phương án thay thế nếu benchmark chứng minh phù hợp.
8. Inference task ghi segmentation mask và uncertainty map vào results bucket riêng tư. Workflow xác minh hoàn thành và lưu vị trí kết quả, phiên bản model, quyết định review và trạng thái vào DynamoDB.
9. Dashboard định kỳ truy vấn API job đã xác thực và sử dụng presigned GET URL có quyền, thời hạn ngắn để lấy kết quả. Dữ liệu human review được lưu tách biệt với ground truth.

#### Các dịch vụ AWS sử dụng

| Dịch vụ AWS | Mục đích dự kiến |
|---|---|
| Amazon Cognito | Xác thực người dùng và cấp token. |
| Amazon API Gateway và AWS Lambda | Phân quyền yêu cầu, kiểm tra quyền sở hữu job, API upload, trạng thái và review. |
| Amazon S3 | Lưu input, dữ liệu trung gian và kết quả riêng tư với mã hóa, quyền truy cập giới hạn và lifecycle. |
| Amazon EventBridge | Định tuyến sự kiện upload S3 đã lọc tới workflow. |
| AWS Step Functions | Điều phối bất đồng bộ, retry lỗi tạm thời và ghi trạng thái cuối. |
| Amazon ECS và AWS Fargate | Chạy inference task container theo nhu cầu trong private subnet của VPC, không có IP công khai. |
| Amazon ECR | Lưu image inference theo phiên bản. |
| Amazon DynamoDB | Lưu job ID, chủ sở hữu, trạng thái, metadata kết quả và quyết định review. |
| Amazon SQS | Nhận lỗi EventBridge gửi sự kiện tới target thông qua dead-letter queue (DLQ). |
| Amazon CloudWatch | Thu thập log, metric API, workflow và inference; cảnh báo lỗi và job thất bại. |
| AWS IAM và Amazon VPC | Tách quyền dịch vụ và giới hạn truy cập mạng của worker. |
| Amazon Bedrock (tùy chọn) | Diễn giải kết quả có căn cứ sau khi MVP được kiểm chứng và ngân sách được duyệt. |

#### Thiết kế thành phần theo AWS Well-Architected

- **Bảo mật:** yêu cầu access token Cognito và kiểm tra quyền sở hữu job tại API; chặn truy cập S3 công khai, mã hóa object và metadata, dùng presigned URL ngắn hạn theo object, cấu hình CORS giới hạn và tách IAM Role tối thiểu cho API, workflow, ECS task và execution. Dùng GitHub Actions OIDC thay cho access key dài hạn.
- **Độ tin cậy:** xác định trạng thái job (chờ upload, đang xử lý, thành công, cần review hoặc thất bại), claim job có điều kiện, retry giới hạn với backoff cho lỗi tạm thời và Catch ghi lỗi cuối. EventBridge DLQ xử lý lỗi gửi sự kiện; lỗi thực thi workflow phải có nhánh xử lý riêng.
- **Mạng:** Fargate chạy trong private subnet và cấu hình đường truy cập cần thiết tới ECR, S3, CloudWatch Logs qua VPC endpoint hoặc NAT theo yêu cầu kết nối và chi phí. Worker không cần endpoint inbound công khai. Availability Zone và chi phí mạng sẽ được rà soát trước khi triển khai.
- **Hiệu năng và chi phí:** lựa chọn Lambda container hay ECS Fargate theo bộ nhớ, kích thước model, thời gian chạy và chi phí đo thực tế. Truyền ảnh ngoài API, chỉ inference theo nhu cầu, giới hạn concurrency và áp dụng quy tắc lưu giữ.
- **Vận hành:** sử dụng log có cấu trúc kèm job ID, CloudWatch metric và alarm, container theo phiên bản, triển khai có thể tái lập và smoke test. Ghi nhận tỷ lệ job thành công, độ trễ và tỷ lệ review, thiết lập cleanup và rollback.

**Tài liệu kiến trúc:** [AWS Serverless Applications Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/general-design-principles.html) · [API Gateway JWT authorizers](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html) · [Tích hợp Step Functions với ECS/Fargate](https://docs.aws.amazon.com/step-functions/latest/dg/connect-ecs.html) · [ECS VPC endpoints](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/vpc-endpoints.html). Biểu tượng: [AWS Labs AWS Icons for PlantUML](https://github.com/awslabs/aws-icons-for-plantuml).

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
| EventBridge, Step Functions và SQS DLQ | Số sự kiện, chuyển trạng thái và request hàng đợi. |
| Cognito | Số người dùng hoạt động và các tính năng xác thực. |
| VPC | Chi phí VPC endpoint hoặc NAT và truyền dữ liệu nếu cần. |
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
