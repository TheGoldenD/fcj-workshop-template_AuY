---
title: "Blog 2"
date: 2026-12-22
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Amazon Bedrock AgentCore: Kết nối AI Agent với công cụ bằng MCP

AI Agent cần truy cập API và hệ thống nghiệp vụ để thực hiện nhiệm vụ. MCP chuẩn hóa kết nối này thông qua host, client và server; Amazon Bedrock AgentCore cung cấp các thành phần triển khai và vận hành tích hợp công cụ trên AWS.

### Các thành phần chính

- **AgentCore Gateway:** tích hợp REST API, Lambda hoặc MCP Server hiện có qua giao diện MCP thống nhất. API schema có thể lưu trên S3.
- **AgentCore Runtime:** triển khai MCP Server tùy chỉnh, đóng gói dưới dạng container image trên Amazon ECR.
- **Cognito và AgentCore Identity:** hỗ trợ xác thực đầu vào và quản lý thông tin xác thực hướng ra ngoài.
- **MCP Client:** khám phá công cụ qua `tools/list` và gọi công cụ qua `tools/call`.
- **CloudWatch:** theo dõi yêu cầu, lỗi và độ trễ.

### Lợi ích và lưu ý

Gateway phù hợp khi cần tích hợp nhanh công cụ hiện có; Runtime phù hợp với logic tùy chỉnh. Hai thành phần có thể kết hợp nhưng không bắt buộc dùng cùng nhau trong mọi yêu cầu. Cần giới hạn quyền, kiểm tra tham số, phòng tránh prompt injection và yêu cầu xác nhận cho thao tác nhạy cảm.

### Sơ đồ kiến trúc

![Amazon Bedrock AgentCore: Kết nối AI Agent với công cụ bằng MCP](../../../images/3-BlogsPosted/blog-2-architecture.png)

*Nguồn: AWS – Generative AI Application Builder on AWS, MCP Server Use Case.*

### Tài liệu tham khảo

- AWS – Generative AI Application Builder on AWS, MCP Server Use Case (bài gốc)

**Link bài viết:** [AWS Study Group VN](https://www.facebook.com/share/p/1E5WGguQUK/?)
