---
title: "Blog 1"
date: 2026-12-22
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS Data Transfer Hub: Tự động hóa truyền tải dữ liệu trên AWS

AWS Data Transfer Hub giúp tạo, theo dõi và quản lý tập trung các tác vụ truyền tải dữ liệu giữa tài khoản, Region và các nền tảng đám mây được hỗ trợ. Giải pháp hỗ trợ đối tượng Amazon S3 và container image Amazon ECR.

### Các thành phần chính

- **CloudFront, S3, Cognito và AppSync:** phân phối giao diện web, xác thực người dùng và quản lý yêu cầu qua GraphQL API.
- **Lambda, Step Functions và CloudFormation:** kiểm tra yêu cầu, điều phối quy trình và triển khai tài nguyên truyền tải.
- **S3 Transfer Engine:** EventBridge lập lịch, SQS đưa công việc sao chép vào hàng đợi và EC2 workers thực hiện truyền dữ liệu.
- **ECR Transfer Engine:** Lambda xác định image cần sao chép; ECS trên Fargate sử dụng Skopeo để chuyển image giữa các registry.
- **DynamoDB và CloudWatch:** lưu trạng thái và hỗ trợ giám sát tác vụ.

### Lợi ích và lưu ý

Giải pháp giảm thao tác thủ công khi di chuyển dữ liệu, đồng bộ giữa các Region và phân phối container image. Cần áp dụng IAM theo nguyên tắc ít đặc quyền, mã hóa và theo dõi chi phí. Do S3 Transfer Engine sử dụng EC2, giải pháp không hoàn toàn serverless.

### Sơ đồ kiến trúc

![AWS Data Transfer Hub: Tự động hóa truyền tải dữ liệu trên AWS](../../../images/3-BlogsPosted/blog-1-architecture.png)

*Nguồn: AWS Solutions Library – Guidance for Data Transfer Hub on AWS.*

### Tài liệu tham khảo

- [AWS Solutions Library](https://aws.amazon.com/solutions/)
- [AWS Data Transfer Hub](https://github.com/awslabs/aws-data-transfer-hub)

**Link bài viết:** [AWS Study Group VN](https://www.facebook.com/share/p/1E8KuNfRxf/?)
