---
title: "Chuẩn bị môi trường và tài nguyên"
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

**Trong trang này:** [Công cụ](#part-5-2-2) · [Mã nguồn](#part-5-2-3) · [Terraform](#part-5-2-5) · [Giao diện](#part-5-2-6) · [Xử lý lỗi](#part-5-2-7)

## 5.2.1 Chọn môi trường {#part-5-2-1}

Nếu chỉ đọc mã nguồn, bạn cần Git và trình soạn thảo. Để chạy **Local**, hãy dùng máy đã cài môi trường Python và có sẵn trọng số mô hình. Để kiểm tra AWS, dùng hồ sơ chỉ đọc được cấp. Bạn chỉ cần Docker khi thực hiện phần dựng container ở mục 5.5.

## 5.2.2 Cài đặt và kiểm tra công cụ {#part-5-2-2}

Chỉ kiểm tra công cụ cần cho cách thực hành đã chọn. Dùng Git để đọc mã nguồn, Python để chạy Local, AWS CLI và Terraform để kiểm tra hạ tầng. Chỉ cần kiểm tra Docker nếu bạn dự định dựng image của worker ở mục 5.5.

```sh
git --version
python3 --version
docker version
terraform version
aws --version
```

## 5.2.3 Tìm các tệp cần dùng {#part-5-2-3}

```sh
git clone https://github.com/LUONGDUCTHINH/marstriage-ai.git
cd marstriage-ai
git checkout --detach 27c7a0f6c24e2690e6841b7ed3190295dad67736
git rev-parse --short HEAD
ls services/research_v1 frontend/e1-offline infra/aws-e1
```

Ghi lại phiên bản mã nguồn trước khi bắt đầu. Mã E1.72 công khai gồm giao diện Local, worker và hạ tầng. Phần On-demand E1.73 còn cần các tệp phát hành của nhóm ở mục 5.2.6. Nếu thiếu tệp, hãy đối chiếu lượt chạy đã lưu ở mục 5.7 thay vì gửi yêu cầu lên AWS.

## 5.2.4 Xác nhận tài khoản và khu vực {#part-5-2-4}

```sh
export AWS_REGION=ap-southeast-2
aws configure list
aws sts get-caller-identity --query Arn
```

**Chỉ dành cho AWS.** Kiểm tra xem CLI và Console có cùng dùng tài khoản phát triển được cấp và khu vực Sydney hay không. Nếu không thấy tài nguyên, hãy kiểm tra lại hồ sơ và khu vực trước. Che mã tài khoản và ARN của vai trò trong ảnh chụp chia sẻ.

**Chuẩn bị phiếu ghi nhận.** Dùng một dòng riêng cho từng môi trường. Giữ mã tài khoản trong ghi chú cá nhân và thay bằng bí danh khi chia sẻ. Kiểm tra phiên bản trước khi sao chép cấu hình giữa các máy.

| Trường | Máy cá nhân | AWS On-demand |
|---|---|---|
| Phiên bản | Commit Git và phiên bản bundle | Gói API và phiên bản ECS |
| Đầu vào | Dung lượng, kích thước và mã băm | Cùng mã băm và thêm phiên bản S3 |
| Đầu ra | Mặt nạ gốc và lịch sử sửa | Trạng thái, ZIP và bản kê |
| Hoàn tất | Đã xuất trước khi đóng | Đã kiểm tra kết quả và trạng thái dừng |

## 5.2.5 Kiểm tra cấu hình Terraform {#part-5-2-5}

Đối chiếu riêng cấu hình gốc, phần tích hợp và phần kích hoạt. API đã triển khai chưa chắc On-demand đã bật. Các bước dưới đây chỉ kiểm tra cấu hình. Người vận hành phụ trách triển khai.

1. Đối chiếu khu vực Sydney (`ap-southeast-2`), môi trường E1 và vai trò được cấp. Tách quyền chạy Lambda, quyền khởi động tác vụ ECS và quyền đọc dữ liệu của worker.
2. Đối chiếu Terraform với ràng buộc phiên bản của dự án và AWS provider với tệp khóa. Nếu có gói E1.73, hãy kiểm tra ba hàm Lambda theo `services/research_v1/ondemand/package.py`.
3. Chạy hai phép kiểm tra ngoại tuyến sau từ gốc dự án. Nếu thiếu gói hoặc provider, ghi lại thành phần thiếu và đọc cấu hình ở các mục tiếp theo.

```sh
.venv/bin/python -B infra/aws-e1/check_root.py
.venv/bin/python -B infra/aws-e1/activation/check.py
```

**Kết quả mong đợi:** các kiểm tra cấu hình và kế hoạch giả lập hoàn tất mà không truy cập trạng thái AWS thật. Chúng không cấp quyền chạy tác vụ.

## 5.2.6 Khởi chạy giao diện Local {#part-5-2-6}

1. Mở Terminal tại thư mục dự án. Commit `27c7a0f` là mốc E1.72. Bản E1.73 cần thêm `services/research_v1/ondemand/` và `frontend/e1-offline/cloud/demand.js`.
2. Trên máy Mac đã chuẩn bị, kiểm tra môi trường Python và thư mục mô hình riêng. Bản sao Git mới không chứa trọng số mô hình.
3. Các lệnh sau dành cho Local. Lệnh cuối khởi chạy phiên bản cũ và chỉ dùng khi cổng 5173 trống. Nếu On-demand đang mở, dùng ngay tab đó.

```sh
git rev-parse --short HEAD
.venv/bin/python --version
ls -d artifacts/docker-build-e1-rc5/bundle
.venv/bin/python -I -B frontend/e1-offline/dual/app.py --open
```

Giữ cửa sổ Terminal mở và chọn **Local** tại [localhost:5173](http://localhost:5173/). Nếu chưa có trọng số, hãy mở ví dụ có sẵn trong bản demo ngoại tuyến. Bạn có thể xem kết quả nhưng không thể chạy mô hình trên ảnh mới.

**E1.73 trên máy đã cấu hình.** Kiểm tra nhãn **AWS Cloud · On-demand** tại localhost:5173. Bộ khởi chạy dùng `app.serve(demand=True)` với cấu hình riêng đã xác minh. Nếu thấy HOLD, bạn đang ở chế độ cũ. Các lệnh kiểm tra ở mục 5.2.5 không bật AWS.

![Giao diện chọn ảnh trên máy cá nhân](../../../images/5-Workshop/local-dashboard.png)

## 5.2.7 Xử lý lỗi khởi động {#part-5-2-7}

| Hiện tượng | Kiểm tra đầu tiên |
|---|---|
| Lỗi import | Chạy `.venv/bin/python -m pip check` và đối chiếu môi trường với bản phát hành. |
| Thiếu mô hình | Kiểm tra đường dẫn bundle từ thư mục gốc. Dùng ví dụ có sẵn nếu thiếu trọng số. |
| Cổng đang bận | Dùng tab đã mở hoặc đóng tiến trình Local trước đó của bạn. |
| Chỉ thấy Docker client | Mở Docker Desktop và kiểm tra phần Server của `docker version`. |

**Tài liệu nền E1.72**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [infra/aws-e1/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/infra/aws-e1/README.md)
