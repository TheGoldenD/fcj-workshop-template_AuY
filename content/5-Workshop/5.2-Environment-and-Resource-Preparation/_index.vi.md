---
title: "Môi trường và các thành phần phụ thuộc"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

Mã nguồn công khai và phiên bản triển khai có phạm vi khác nhau. E1.72 mô tả giao diện Local, chương trình xử lý và hạ tầng. Kết quả trên AWS trong báo cáo đến từ E1.73, phiên bản có thêm API và giao diện cho chế độ On-demand.

[Công cụ](#part-5-2-1) · [Cấu hình AWS](#part-5-2-2) · [Giao diện](#part-5-2-3)

## 5.2.1 Phiên bản mã nguồn và môi trường chạy {#part-5-2-1}

Git xác định phiên bản mã nguồn. Chế độ Local còn phụ thuộc vào môi trường Python và bộ trọng số riêng của mô hình. Bản sao từ kho mã nguồn không có sẵn hai thành phần này. Docker phục vụ việc đóng gói chương trình xử lý ARM64 và không cần thiết khi xem kết quả đã lưu.

**Lệnh tham khảo: phiên bản công cụ và mã nguồn E1.72 (`27c7a0f`).**

```sh
git --version
python3 --version
docker version
terraform version
aws --version
```

```sh
git clone https://github.com/LUONGDUCTHINH/marstriage-ai.git
cd marstriage-ai
git checkout --detach 27c7a0f6c24e2690e6841b7ed3190295dad67736
git rev-parse --short HEAD
ls services/research_v1 frontend/e1-offline infra/aws-e1
```

Hai chế độ lưu thông tin về mỗi lần chạy theo cách khác nhau. Giá trị băm của ảnh là cơ sở đối chiếu chung vì hai tệp trùng tên vẫn có thể khác nội dung.

| Trường | Máy cá nhân | AWS On-demand |
|---|---|---|
| Phiên bản | Commit Git và phiên bản bundle | Gói API và phiên bản ECS |
| Đầu vào | Dung lượng, kích thước và mã băm | Cùng mã băm và thêm phiên bản S3 |
| Đầu ra | Mặt nạ gốc và lịch sử sửa | Trạng thái, ZIP và bản kê |
| Hoàn tất | Đã xuất trước khi đóng | Đã kiểm tra kết quả và trạng thái dừng |

## 5.2.2 Tài khoản AWS và cấu hình Terraform {#part-5-2-2}

Cấu hình AWS sử dụng tài khoản phát triển tại Sydney. Tài khoản và khu vực quyết định những tài nguyên hiển thị khi người đánh giá dùng quyền chỉ đọc. Ví dụ AWS CLI dưới đây xác định môi trường mà không thay đổi tài nguyên.

```sh
export AWS_REGION=ap-southeast-2
aws configure list
aws sts get-caller-identity --query Arn
```

Cấu hình Terraform gốc mô tả hạ tầng. Phần tích hợp kết nối các thành phần, còn phần kích hoạt quyết định chế độ On-demand có nhận công việc hay không. Vì thế, API có thể tồn tại ngay cả khi hệ thống chưa nhận yêu cầu. Dự án quy định phiên bản Terraform và lưu phiên bản các provider trong tệp khóa.

Hai chương trình kiểm tra ngoại tuyến dưới đây đánh giá cấu hình gốc và phần kích hoạt. Chúng không triển khai dịch vụ và cũng không chứng minh một yêu cầu thực tế đã thành công.

```sh
.venv/bin/python -B infra/aws-e1/check_root.py
.venv/bin/python -B infra/aws-e1/activation/check.py
```

## 5.2.3 Các chế độ giao diện và giới hạn {#part-5-2-3}

Trên máy phát triển, phiên bản cũ phục vụ [giao diện](http://localhost:5173/) tại cổng 5173. Chế độ **Local** dùng CPU và bộ mô hình riêng. Bản minh họa ngoại tuyến chỉ hiển thị kết quả có sẵn, không phân tích ảnh mới.

**Thông tin môi trường và lệnh khởi chạy Local.**

```sh
git rev-parse --short HEAD
.venv/bin/python --version
ls -d artifacts/docker-build-e1-rc5/bundle
.venv/bin/python -I -B frontend/e1-offline/dual/app.py --open
```

Bản E1.73 dùng `app.serve(demand=True)` cùng cấu hình riêng, `services/research_v1/ondemand/` và `frontend/e1-offline/cloud/demand.js`. Nhãn **AWS Cloud · On-demand** giúp phân biệt chế độ này với màn hình **HOLD** của bản cũ.

![Màn hình Local với nút chọn tệp và vùng thả ảnh](../../../images/5-Workshop/local-dashboard.png)

*Hình 5.2.1. Ở chế độ Local, người dùng có thể chọn tệp hoặc kéo thả ảnh từ máy tính vào giao diện.*

Thiếu thư viện khiến Python không thể nạp mô-đun, còn thiếu trọng số khiến mô hình không thể dự đoán. Cổng đã có tiến trình sử dụng ảnh hưởng đến việc mở giao diện. Docker client không kết nối được với Docker Engine chỉ ảnh hưởng đến khâu tạo ảnh container.

**Tài liệu nền E1.72**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [infra/aws-e1/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/README.md)
