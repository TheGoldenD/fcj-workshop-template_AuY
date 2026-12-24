---
title: "Blog 3"
date: 2026-12-22
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Hiện đại hóa quy trình KYC bằng Agentic AI và Amazon Bedrock AgentCore

## 1. Giới thiệu

Know Your Customer (KYC) là quy trình xác minh danh tính và đánh giá rủi ro khách hàng trong lĩnh vực tài chính. KYC truyền thống thường phụ thuộc vào kiểm tra thủ công, dữ liệu phân tán và xử lý tuần tự. Agentic AI cho phép nhiều Agent chuyên biệt phối hợp để phân tích hồ sơ, đối chiếu dữ liệu, phát hiện gian lận và hỗ trợ đánh giá tuân thủ.

## 2. Kiến trúc tổng thể

![Hiện đại hóa quy trình KYC bằng Agentic AI và Amazon Bedrock AgentCore](../../../images/3-BlogsPosted/blog-3-architecture.png)

*Hình 1. Sơ đồ kiến trúc gốc. Nguồn: AWS Architecture Blog – Modernizing KYC with AWS serverless solutions and agentic AI for financial services.*

Kiến trúc sử dụng Amazon MSK để tiếp nhận sự kiện, AWS Lambda để tích hợp, AgentCore để điều phối các Agent, Knowledge Base để truy xuất chính sách và DynamoDB để lưu kết quả. Gateway kết nối các Agent với hệ thống tài chính hiện có. AI hỗ trợ ra quyết định, không thay thế chuyên viên đối với hồ sơ phức tạp hoặc rủi ro cao.

## 3. Quy trình xử lý KYC

- **Amazon MSK:** tiếp nhận sự kiện qua các Kafka Topic: KYC Requests, Documents Uploaded, ID Verification Results và Transaction Events.
- **AWS Lambda:** kiểm tra cấu trúc, chuẩn hóa dữ liệu, xác định mã hồ sơ và kích hoạt AgentCore Runtime.
- **AgentCore Runtime:** thực thi Supervisor Agent và năm Agent chuyên biệt. Supervisor phân phối công việc, điều phối song song khi có thể, xử lý phụ thuộc và tổng hợp kết quả.

## 4. Năm AI Agent chuyên biệt

- **Identity Verification Agent:** đối chiếu thông tin cá nhân, giấy tờ và kết quả xác minh từ nguồn đáng tin cậy.
- **Document Analysis Agent:** phân tích tài liệu, trích xuất thông tin và phát hiện hồ sơ thiếu hoặc không nhất quán.
- **Fraud Detection Agent:** phân tích dấu hiệu bất thường, dữ liệu giao dịch và cảnh báo gian lận để hỗ trợ kiểm tra.
- **Compliance & Risk Agent:** truy xuất quy định KYC/AML, đánh giá mức độ đầy đủ và rủi ro, đề xuất thẩm định bổ sung.
- **Customer Experience Agent:** theo dõi tiến độ, hướng dẫn bổ sung hồ sơ và cải thiện trải nghiệm khách hàng.

## 5. Các thành phần hỗ trợ Agent

Amazon Bedrock cung cấp mô hình nền tảng để phân tích và suy luận; AgentCore Memory lưu ngữ cảnh; Identity quản lý thông tin xác thực; Gateway cung cấp kết nối đến API, Lambda và MCP Server. Các công cụ và chính sách điều phối phải được định nghĩa trong ứng dụng.

## 6. Cơ sở tri thức KYC bằng RAG

Tài liệu chính sách, KYC/AML và hướng dẫn nội bộ được lưu trên Amazon S3, chia nhỏ (chunking), bổ sung metadata và chuyển thành embedding. Amazon OpenSearch Serverless lưu chỉ mục vector. Bedrock Knowledge Bases truy xuất đoạn tài liệu liên quan và cung cấp ngữ cảnh cho Agent, giúp cập nhật tri thức mà không cần huấn luyện lại mô hình. RAG không loại bỏ hoàn toàn sai sót của AI; cần kiểm tra nguồn và kết quả truy xuất.

## 7. Tích hợp hệ thống và phản hồi kết quả

AgentCore Gateway kết nối AWS Lambda với hệ thống quản lý khách hàng, giám sát giao dịch, quản lý hồ sơ, Risk/AML và Core Banking. DynamoDB lưu trạng thái, kết quả xác minh và thông tin rủi ro. Kết quả được phát hành qua Kafka Topic KYC Decisions, Case Management Events và Fraud Alerts để các hệ thống liên quan tiếp nhận.

Ví dụ, khi khách hàng đăng ký mở tài khoản, MSK nhận sự kiện, Lambda chuẩn hóa dữ liệu, Supervisor điều phối các Agent xác minh và đối chiếu chính sách. Kết quả được phân loại thành hồ sơ đáp ứng yêu cầu, cần bổ sung hoặc cần chuyên viên xem xét; sau đó lưu và phân phối đến hệ thống nghiệp vụ.

## 8. Lợi ích và ứng dụng

Kiến trúc hướng sự kiện và Multi-Agent hỗ trợ giảm thao tác thủ công, xử lý song song, tăng khả năng mở rộng, truy xuất căn cứ đánh giá và tận dụng hạ tầng hiện có. Có thể ứng dụng cho mở tài khoản trực tuyến, Fintech, hỗ trợ AML, xác minh doanh nghiệp (KYB) và tái xác minh khách hàng.

## 9. Bảo mật, giám sát và chi phí

- **Bảo mật dữ liệu:** mã hóa, IAM least privilege, giới hạn dữ liệu Agent được truy cập, quản lý vòng đời dữ liệu và tránh ghi thông tin nhạy cảm vào logs.
- **Kiểm soát AI:** kiểm tra bằng nguồn đáng tin cậy, quy tắc nghiệp vụ, chống prompt injection, phân quyền công cụ và kiểm tra tham số. Human-in-the-Loop đối với hồ sơ thiếu bằng chứng, có cảnh báo hoặc rủi ro cao.
- **Độ ổn định:** sử dụng mã hồ sơ duy nhất, idempotency, retry, xử lý sự kiện thất bại và giám sát Kafka Consumer Lag.
- **Đánh giá:** theo dõi thời gian xử lý, throughput, lỗi, tỷ lệ kiểm tra thủ công, độ chính xác trích xuất, false positive/negative và chi phí mỗi hồ sơ qua CloudWatch/AgentCore Observability. Đánh giá gian lận cần dữ liệu đã xác minh.

Chi phí phụ thuộc vào MSK, model/token, AgentCore, Lambda, lưu trữ, OpenSearch và API xác minh. Có thể tối ưu mô hình theo nhiệm vụ, số lần gọi công cụ và truy xuất Knowledge Base.

## 10. Kết luận

Agentic AI kết hợp với kiến trúc hướng sự kiện trên AWS giúp hiện đại hóa KYC, nhưng hiệu quả thực tế phụ thuộc vào chất lượng dữ liệu, chính sách nghiệp vụ, bảo mật và sự giám sát của con người.

### Tài liệu tham khảo

- AWS Architecture Blog – Modernizing KYC with AWS serverless solutions and agentic AI for financial services
- [Amazon Bedrock AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/)
- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/)

**Link bài viết:** [AWS Study Group VN](https://www.facebook.com/share/p/1GtuCn62aP/?)
