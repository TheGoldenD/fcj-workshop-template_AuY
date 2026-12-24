---
title: "Blog 3"
date: 2026-12-22
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Hiện đại hóa quy trình KYC bằng Agentic AI và Amazon Bedrock AgentCore

Know Your Customer (KYC) là quy trình xác minh danh tính và đánh giá rủi ro khách hàng. Kiến trúc hướng sự kiện kết hợp nhiều AI Agent có thể giảm thao tác thủ công và điều phối phân tích tài liệu, phát hiện gian lận và đánh giá tuân thủ.

### Quy trình hoạt động

- **Amazon MSK và AWS Lambda:** tiếp nhận sự kiện KYC, kiểm tra dữ liệu và kích hoạt AgentCore Runtime.
- **Supervisor Agent:** điều phối năm Agent chuyên biệt về xác minh danh tính, phân tích tài liệu, phát hiện gian lận, tuân thủ và rủi ro, trải nghiệm khách hàng.
- **Bedrock Knowledge Bases:** truy xuất chính sách KYC/AML bằng RAG, với tài liệu lưu trên S3 và chỉ mục vector trên OpenSearch Serverless.
- **AgentCore Gateway, Identity và Memory:** kết nối công cụ nghiệp vụ, quản lý thông tin xác thực và lưu ngữ cảnh.
- **DynamoDB và MSK:** lưu kết quả hồ sơ và phân phối sự kiện quyết định hoặc cảnh báo đến hệ thống liên quan.

### Lợi ích và lưu ý

Kiến trúc hỗ trợ xử lý song song, mở rộng và truy xuất căn cứ đánh giá. Cần mã hóa dữ liệu, giới hạn quyền truy cập, giám sát độ ổn định và chi phí, đồng thời yêu cầu chuyên viên xem xét hồ sơ rủi ro cao hoặc chưa đủ bằng chứng. AI hỗ trợ ra quyết định, không thay thế người chịu trách nhiệm.

### Sơ đồ kiến trúc

![Hiện đại hóa quy trình KYC bằng Agentic AI và Amazon Bedrock AgentCore](../../../images/3-BlogsPosted/blog-3-architecture.png)

*Nguồn: AWS Architecture Blog – Modernizing KYC with AWS serverless solutions and agentic AI for financial services.*

### Tài liệu tham khảo

- AWS Architecture Blog – Modernizing KYC with AWS serverless solutions and agentic AI for financial services
- [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/)

**Link bài viết:** [AWS Study Group VN](https://www.facebook.com/share/p/1GtuCn62aP/?)
