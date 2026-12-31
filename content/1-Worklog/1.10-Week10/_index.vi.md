---
title: "Nhật ký công việc tuần 10"
date: 2026-12-21
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**Thời gian:** 21/12/2026 – 25/12/2026

Trong tuần này, tôi tập trung chỉnh sửa bản đề xuất và báo cáo workshop của dự án MarsTriage AI. Tôi đối chiếu sơ đồ kiến trúc với sơ đồ quy trình xử lý để đảm bảo cả hai cùng mô tả đúng cách hệ thống hoạt động.

### Công việc đã thực hiện

| Nội dung | Công việc của tôi |
| --- | --- |
| Bản đề xuất | Tôi cập nhật sơ đồ kiến trúc AWS và mô tả đường đi của một yêu cầu từ trình duyệt đến tác vụ suy luận. Tôi tách rõ hai thao tác của bộ điều phối: gửi mã công việc vào Amazon SQS và khởi chạy tác vụ Fargate. |
| Workshop | Tôi đưa phần tổng quan về môi trường AWS lên đầu phần giới thiệu, gộp các mục có nội dung liên quan và chuyển cách viết từ hướng dẫn từng bước sang báo cáo về dự án. |
| Sơ đồ và chú thích | Tôi đối chiếu các sơ đồ với nội dung trong báo cáo, sau đó đặt số thứ tự và chú thích bên dưới mỗi hình. |
| Báo cáo trên Hugo | Tôi sắp xếp các trang tiếng Anh và tiếng Việt, chuẩn bị nội dung và hình ảnh của workshop để đăng lên GitHub Pages. |

### Điều tôi học được

Khi theo dõi quá trình xử lý một bức ảnh từ đầu đến cuối, tôi thấy dễ giải thích hơn vì sao trình duyệt tải ảnh trực tiếp lên S3 còn hàng đợi chỉ nhận mã công việc. Cách này cũng giúp tôi phát hiện những chỗ mà chú thích mô tả một bước khác với bước thể hiện trong sơ đồ.

### Tài liệu tham khảo

- [Kho mã nguồn dự án](https://github.com/LUONGDUCTHINH/marstriage-ai)
- [Tổng quan workshop](../../5-workshop/)

### Video học tập

**AWS Certified Cloud Practitioner Certification Course 2026 (freeCodeCamp.org)** — Cách tính giá, thanh toán và khung kiến trúc AWS Well-Architected.

{{< youtube 7HKot-brXFE >}}
