---
title: "Blog 2"
date: 2026-12-22
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Amazon Bedrock AgentCore: Kết nối AI Agent với công cụ bằng MCP

## 1. Giới thiệu

AI Agent cần kết nối API, cơ sở dữ liệu và công cụ nghiệp vụ để thực hiện nhiệm vụ thay vì chỉ trả lời câu hỏi. Model Context Protocol (MCP) chuẩn hóa phương thức giao tiếp này, còn Amazon Bedrock AgentCore cung cấp môi trường triển khai, xác thực và vận hành các kết nối trên AWS.

MCP gồm Host (ứng dụng AI), Client (thành phần kết nối) và Server (cung cấp tools, resources, prompts). Kiến trúc trong bài tập trung vào AgentCore Gateway, Runtime và Identity.

## 2. Kiến trúc tổng thể

![Amazon Bedrock AgentCore: Kết nối AI Agent với công cụ bằng MCP](../../../images/3-BlogsPosted/blog-2-architecture.png)

*Hình 1. Sơ đồ kiến trúc gốc. Nguồn: AWS – Generative AI Application Builder on AWS, MCP Server Use Case.*

Giải pháp hỗ trợ hai hướng: dùng Gateway để tích hợp công cụ hiện có hoặc Runtime để triển khai MCP Server tùy chỉnh. Cognito quản lý xác thực đầu vào, Identity hỗ trợ xác thực hướng ra ngoài và CloudWatch giám sát hoạt động.

## 3. Quy trình hoạt động

- **1–2. Business Users, Client và Cognito:** người dùng gửi yêu cầu qua ứng dụng; Cognito xác thực và cung cấp token cho các yêu cầu được bảo vệ.
- **3–4. AgentCore Gateway và S3:** tích hợp REST API, Lambda hoặc MCP Server hiện có; S3 lưu API schema khi cần (ví dụ OpenAPI). Gateway cung cấp giao diện MCP thống nhất cho các công cụ.
- **3–5. AgentCore Runtime và ECR:** xây dựng MCP Server tùy chỉnh, đóng gói Docker image, đẩy lên ECR rồi triển khai trong Runtime. Gateway và Runtime không bắt buộc nối tiếp trong mỗi yêu cầu.
- **6. AgentCore Identity:** quản lý thông tin xác thực để gọi hệ thống bên ngoài, ví dụ OAuth 2.0 hoặc API key; hệ thống đích vẫn phải kiểm tra quyền.
- **7. Tool invocations:** Client khám phá công cụ qua `tools/list`, lựa chọn và gọi qua `tools/call`; kết quả được trả về ứng dụng AI.
- **8. CloudWatch:** theo dõi logs, số lượng request, tỷ lệ thành công, lỗi, latency và thiết lập cảnh báo khi cần.

## 4. Lựa chọn Gateway hay Runtime?

**Gateway:** phù hợp khi đã có API/Lambda và cần tích hợp nhanh, giảm công sức xây dựng lớp chuyển đổi.

**Runtime:** phù hợp khi cần mã nguồn, thư viện và logic nghiệp vụ tùy chỉnh. Có thể kết hợp bằng cách đăng ký MCP Server chạy trên Runtime làm target của Gateway.

## 5. Ứng dụng và lưu ý triển khai

Kiến trúc phù hợp với trợ lý doanh nghiệp, phân tích dữ liệu, logistics, chăm sóc khách hàng và vận hành CNTT. Ví dụ, AI Agent có thể truy vấn trạng thái đơn hàng bằng API được tích hợp qua Gateway.

Cần giới hạn quyền công cụ, tách thao tác đọc/ghi, kiểm tra tham số và phòng tránh prompt injection; yêu cầu xác nhận đối với thao tác quan trọng. Theo dõi độ trễ, tỷ lệ lỗi, độ chính xác lựa chọn công cụ và chi phí mỗi request.

## 6. Kết luận

AgentCore và MCP giúp chuẩn hóa tích hợp, tái sử dụng hệ thống hiện có và giảm gánh nặng vận hành. Ứng dụng Agentic AI hoàn chỉnh vẫn cần mô hình AI, logic điều phối, phân quyền và kiểm thử.

### Tài liệu tham khảo

- AWS – Generative AI Application Builder on AWS, MCP Server Use Case (bài gốc)

**Link bài viết:** [AWS Study Group VN](https://www.facebook.com/share/p/1E5WGguQUK/?)
