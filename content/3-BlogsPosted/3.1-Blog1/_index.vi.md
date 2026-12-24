---
title: "Blog 1"
date: 2026-12-22
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS Data Transfer Hub: Tự động hóa truyền tải dữ liệu trên AWS

## 1. Giới thiệu

AWS Data Transfer Hub là giải pháp quản lý tập trung và tự động hóa việc truyền tải dữ liệu giữa các tài khoản, AWS Regions và nền tảng đám mây được hỗ trợ. Giải pháp tập trung vào hai loại dữ liệu: Amazon S3 Objects (tệp tin, hình ảnh, tập dữ liệu) và Amazon ECR Images (container image). Người dùng có thể tạo tác vụ, theo dõi tiến độ và xử lý lỗi qua giao diện web.

## 2. Kiến trúc tổng thể

![AWS Data Transfer Hub: Tự động hóa truyền tải dữ liệu trên AWS](../../../images/3-BlogsPosted/blog-1-architecture.png)

*Hình 1. Sơ đồ kiến trúc gốc. Nguồn: AWS Solutions Library – Guidance for Data Transfer Hub on AWS.*

**Customer’s AWS Account:** triển khai giao diện, xác thực, API, điều phối, thực thi và lưu trạng thái tác vụ.

**AWS Managed Account:** cung cấp các mẫu triển khai thành phần sao chép trên S3 và Docker image trên ECR. Sự phân chia này giúp chuẩn hóa và tái sử dụng tài nguyên.

## 3. Quy trình hoạt động

- **1. CloudFront và S3:** lưu trữ và phân phối giao diện web.
- **2–3. AppSync và Cognito/OIDC:** xác thực người dùng trước khi truy cập GraphQL API để tạo, quản lý và truy vấn tác vụ.
- **4–5. Lambda, Step Functions và CloudFormation:** kiểm tra yêu cầu, điều phối workflow và tự động triển khai hạ tầng theo mẫu (Infrastructure as Code).
- **6–7. S3, ECR, ECS và Fargate:** lấy mẫu triển khai từ tài khoản AWS quản lý; chạy tác vụ sao chép image bằng container trên Fargate.
- **8. DynamoDB:** lưu thông tin cấu hình và trạng thái tác vụ; AppSync truy xuất để hiển thị kết quả.

## 4. Hai cơ chế truyền tải

**S3 Transfer Engine:** EventBridge kích hoạt theo lịch; thành phần kiểm tra xác định object cần sao chép, đưa công việc vào SQS. EC2 workers lấy công việc từ hàng đợi và truyền dữ liệu đến S3 đích. DynamoDB lưu trạng thái từng object, CloudWatch hỗ trợ giám sát. Một số nguồn S3 còn hỗ trợ kích hoạt theo sự kiện.

**ECR Transfer Engine:** Lambda xác định image cần sao chép; ECS điều phối container chạy trên Fargate, sử dụng Skopeo để chuyển image giữa registry. DynamoDB ghi nhận kết quả. Vì S3 Transfer Engine dùng EC2, toàn bộ Data Transfer Hub không hoàn toàn serverless.

## 5. Lợi ích, ứng dụng và lưu ý

Giải pháp giúp giảm thao tác thủ công, chuẩn hóa triển khai, theo dõi trạng thái và mở rộng năng lực xử lý. Các ứng dụng tiêu biểu gồm cloud migration, đồng bộ dữ liệu giữa accounts/regions, phân phối image cho DevOps, sao chép dữ liệu hỗ trợ disaster recovery và truyền tập dữ liệu AI/ML.

Cần áp dụng IAM least privilege, mã hóa và theo dõi chi phí truyền dữ liệu, EC2/Fargate, lưu trữ và số lượng request. Hiệu suất phụ thuộc vào băng thông, giới hạn dịch vụ và cấu hình; disaster recovery vẫn cần quy trình khôi phục và mục tiêu RPO/RTO.

## 6. Kết luận

Data Transfer Hub kết hợp serverless, container, hàng đợi và IaC để xây dựng một hệ thống truyền tải dữ liệu linh hoạt, tự động hóa và dễ quản lý.

### Tài liệu tham khảo

- [AWS Solutions Library](https://aws.amazon.com/solutions/)
- [AWS Data Transfer Hub](https://github.com/awslabs/aws-data-transfer-hub)

**Link bài viết:** [AWS Study Group VN](https://www.facebook.com/share/p/1E8KuNfRxf/?)
