---
title: "Kiểm thử tích hợp và đánh giá kết quả"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

Lần chạy E1.73 được lưu tại Sydney tạo ra tệp ZIP chứa đủ 13 tệp dự kiến. Giá trị băm của cả 13 tệp đều khớp với bản kê khai. Kết quả này xác nhận bộ tệp được chuyển đến người dùng còn nguyên vẹn. Độ chính xác của đường biên địa hình và việc giải phóng lượt xử lý cần có bằng chứng riêng.

[Local](#part-5-7-1) · [AWS On-demand](#part-5-7-2) · [Hiệu chỉnh](#part-5-7-3) · [Bộ tệp](#part-5-7-4) · [Thời gian](#part-5-7-5)

## 5.7.1 Xử lý ảnh ở chế độ Local {#part-5-7-1}

Giao diện Local nhận ảnh JPEG hoặc PNG tối đa 10 MiB, với mỗi chiều không quá 4.096 điểm ảnh. Ví dụ cho thấy phần ảnh cắt ở giữa trước khi mô hình chạy trên CPU. Hai ảnh cùng tên chưa đủ để kết luận phiên bản chạy trên AWS đã xử lý cùng một vùng ảnh.

![Hình 5.7.1. Giao diện Local nhận ảnh từ máy người dùng.](../../../images/5-Workshop/demo/frame-9.jpg)

*Hình 5.7.1. Giao diện Local nhận ảnh từ máy người dùng.*

![Hình 5.7.2. Màn hình xem trước hiển thị ảnh Mars.jpg với kích thước 1024 × 1024 điểm ảnh.](../../../images/5-Workshop/demo/frame-6.jpg)

*Hình 5.7.2. Màn hình xem trước hiển thị ảnh Mars.jpg với kích thước 1024 × 1024 điểm ảnh.*

![Khi SegFormer-B0 chạy trên CPU, nút phân tích chuyển sang trạng thái “Đang phân tích”.](../../../images/5-Workshop/demo/frame-7.jpg)

*Hình 5.7.3. Khi SegFormer-B0 chạy trên CPU, nút phân tích chuyển sang trạng thái “Đang phân tích”.*

Để so sánh Local (L1) với AWS (C1), hai lần chạy cần dùng cùng dữ liệu ảnh, vùng cắt, trọng số và phiên bản ứng dụng. Điểm nằm trong vùng đồng nhất giúp phát hiện sai khác về lớp địa hình, còn điểm ở mép đá giúp nhận ra độ lệch nhỏ giữa hai mặt nạ. Các ảnh chụp hiện có chưa ghi lại một cặp kết quả đáp ứng đủ điều kiện này.

## 5.7.2 Gửi ảnh qua AWS On-demand {#part-5-7-2}

Hồ sơ E1.73 ghi nhận một ảnh được tiếp nhận. Cognito xác thực người dùng, trình duyệt tải ảnh lên S3 và API tiếp nhận công việc. Hệ thống tính lượt này vào hạn mức chung dù kết quả xử lý sau đó thành công hay thất bại.

![Hình 5.7.4. Giao diện đám mây sử dụng Amazon Cognito để đăng nhập.](../../../images/5-Workshop/demo/frame-5.jpg)

*Hình 5.7.4. Giao diện đám mây sử dụng Amazon Cognito để đăng nhập.*

![Hình 5.7.5. Màn hình đăng nhập Cognito đã ẩn thông tin tài khoản.](../../../images/5-Workshop/demo/cognito.jpg)

*Hình 5.7.5. Màn hình đăng nhập Cognito đã ẩn thông tin tài khoản.*

![Hình 5.7.6. Giao diện theo dõi ảnh qua mã công việc. Ảnh chụp đã ẩn mã này.](../../../images/5-Workshop/demo/aws-job.jpg)

*Hình 5.7.6. Giao diện theo dõi ảnh qua mã công việc. Ảnh chụp đã ẩn mã này.*

Trình duyệt hỏi trạng thái khoảng năm giây một lần trong tối đa 840 giây. Khi hết thời gian, trình duyệt ngừng truy vấn nhưng máy chủ có thể đã lưu kết quả của cùng công việc. Việc hết thời gian chờ trên trình duyệt chưa đủ để kết luận chương trình xử lý gặp lỗi.

## 5.7.3 Chất lượng dự đoán và hiệu chỉnh thủ công {#part-5-7-3}

Đá và bóng đổ là ví dụ cho sự khác biệt giữa độ tin cậy của nhãn và độ chính xác của đường biên. Lớp phủ đặt đường biên dự đoán lên ảnh gốc. Các mảng dữ liệu cho biết mô hình phân bổ xác suất cho những lớp cạnh tranh tại từng điểm ảnh như thế nào.

| Tệp hoặc lớp | Vai trò khi đánh giá |
|---|---|
| `input_resized.png` | Khung tham chiếu cho các mốc địa hình và vùng đệm. |
| `mask_ids.png` | Nhãn địa hình dạng số nguyên dùng để đếm điểm ảnh. |
| `mask_color.png` và `overlay.png` | Đường biên dự đoán so với ảnh gốc. |
| `confidence.npy` | Xác suất đã hiệu chỉnh của lớp có xác suất cao nhất. |
| `entropy.npy` và `calibrated_entropy.npy` | Độ bất định trước và sau khi hiệu chỉnh bằng nhiệt độ. |
| `terrain_concern.npy` | Trọng số địa hình kết hợp với độ bất định đã hiệu chỉnh. Điểm này không xác nhận một tuyến đường an toàn. |

![Hình 5.7.7. Giao diện AWS ghi nhận đủ 13 tệp và hiển thị lớp phủ phân vùng.](../../../images/5-Workshop/demo/aws-mask.jpg)

*Hình 5.7.7. Giao diện AWS ghi nhận đủ 13 tệp và hiển thị lớp phủ phân vùng.*

![Hình 5.7.8. Thanh phân cách chia ảnh gốc và lớp mức lưu ý trên AWS.](../../../images/5-Workshop/demo/frame-3.jpg)

*Hình 5.7.8. Thanh phân cách chia ảnh gốc và lớp mức lưu ý trên AWS.*

![Hình 5.7.9. Chế độ Local có lớp mức lưu ý và bảng đánh giá riêng để hiệu chỉnh nhãn.](../../../images/5-Workshop/demo/frame-8.jpg)

*Hình 5.7.9. Chế độ Local có lớp mức lưu ý và bảng đánh giá riêng để hiệu chỉnh nhãn.*

**Độ bất định.** Hai điểm ảnh có thể có cùng xác suất cao nhất nhưng entropy khác nhau. Ví dụ, `[0.50, 0.50, 0, 0]` có entropy chuẩn hóa là 0,50, còn `[0.50, 0.25, 0.25, 0]` có giá trị 0,75. Ở điểm thứ hai, xác suất phân bố trên ba lớp thay vì hai.

E1 lấy trung bình 10% giá trị entropy gốc cao nhất, tính cả vùng đệm. Sau khi làm tròn lên, nhóm này gồm 6.554 trong 65.536 điểm ảnh. Phép tính dưới đây tương ứng với trường `uncertainty_top10_mean_entropy` trong `result.json`. Ngưỡng này đánh dấu ảnh cần xem xét, không đo tỷ lệ điểm ảnh bị phân loại sai.

```python
import math
import numpy as np

h = np.load("entropy.npy", allow_pickle=False)
assert h.shape == (256, 256) and np.isfinite(h).all()
assert h.min() >= 0 and h.max() <= 1
k = math.ceil(0.1 * h.size)
score = np.sort(h.ravel())[-k:].mean(dtype=np.float64)
print(k, score, score >= 0.5229944672944172)
```

**Hiệu chỉnh thủ công.** Local cho phép xuất riêng dự đoán gốc, mặt nạ đã sửa và lịch sử chỉnh sửa. Ví dụ, người đánh giá có thể dịch đường biên từ mép bóng đổ về đúng mép đá. Đoạn mã dưới đây so sánh `mask_ids.png` với `corrected_ids.png` để xác định các thay đổi có nằm trong vùng hình chữ nhật hay không. Phép so sánh này không đánh giá độ chính xác của nhãn mới. Hồ sơ hiện có chưa có cặp mặt nạ ghi nhận một lần sửa hoàn chỉnh.

```python
from PIL import Image
import numpy as np

before = np.asarray(Image.open("mask_ids.png"))
after = np.asarray(Image.open("corrected_ids.png"))
assert before.ndim == 2 and before.shape == after.shape
x0, y0, x1, y1 = 40, 60, 80, 90
assert 0 <= x0 < x1 <= before.shape[1]
assert 0 <= y0 < y1 <= before.shape[0]
changed = before != after
outside = changed.copy()
outside[y0:y1, x0:x1] = False
assert changed.any() and not outside.any()
print(int(changed.sum()))
```

**Đánh giá mô hình.** Intersection over Union (IoU) đo độ chồng lấp giữa vùng dự đoán và vùng được gán nhãn độc lập. Ví dụ, với 80 điểm ảnh đúng, 10 điểm thừa và 20 điểm bỏ sót, IoU bằng 80 / 110 ≈ 0,727. Tài liệu mô hình E1 ghi nhận mIoU **0,831145** trên tập kiểm định dùng để chọn mô hình và **0,769658** trên tập `test_min3` trước đó. Hai chỉ số này phản ánh kết quả trên các tập dữ liệu tương ứng, không đánh giá riêng bức ảnh này hay tác động của việc sửa nhãn.

## 5.7.4 Phạm vi kiểm thử và tính toàn vẹn của tệp nén {#part-5-7-4}

Hồ sơ có bằng chứng cho bốn trong mười trường hợp. Năm trường hợp chưa có bản ghi thực thi. Trường hợp còn lại liên quan đến trạng thái cuối của tác vụ ECS và lượt xử lý, điều mà ảnh tổng quan cụm chưa thể xác nhận.

| Mã | Tình huống | Kết quả mong đợi | Bằng chứng hiện có | Trạng thái |
|---|---|---|---|---|
| TC01 | Ảnh JPEG hợp lệ ở Local | Ảnh xem trước đúng tệp | Mars.jpg, 1024 × 1024 | Đã ghi nhận |
| TC02 | Tệp văn bản | Không chạy mô hình | Chưa có bản ghi | Chưa thử |
| TC03 | Ảnh trên 10 MiB | Chặn tải lên | Chỉ có giới hạn phía trình duyệt | Chưa thử |
| TC04 | Một yêu cầu E1.73 | `SUCCEEDED` | Nhật ký báo thành công | Đã ghi nhận |
| TC05 | Truy vấn chưa đăng nhập | Không trả dữ liệu | Chưa có phản hồi lưu lại | Chưa thử |
| TC06 | Yêu cầu thứ 11 | HTTP 429, không tạo tác vụ | Chỉ có chính sách trong mã nguồn | Chưa thử |
| TC07 | Sửa trong một vùng | Không đổi điểm ảnh ngoài vùng | Chưa có cặp mặt nạ | Chưa thử |
| TC08 | Tệp nén kết quả | 13 tệp riêng biệt | Danh sách tệp ZIP | Đã ghi nhận |
| TC09 | Kết thúc tác vụ | `STOPPED` và `FINISHED` | Thiếu bản ghi đối chiếu tác vụ và lượt xử lý | Chưa xác minh |
| TC10 | Mã băm các tệp | Khớp cả 13 tệp | E1.73: 13/13 | Đã ghi nhận |

Lần chạy tại Sydney ngày **30/12/2026** tạo bốn tệp ảnh, bốn mảng NumPy, bốn ảnh xem trước và một tệp JSON. Mã băm của cả 13 tệp đều khớp với `completed.json`. Bản kê khai này nằm riêng trên S3, ngoài bộ tệp tải về.

Đoạn mã sau đọc trực tiếp tệp ZIP đã lưu, phát hiện tên tệp thiếu, thừa hoặc trùng trước khi đối chiếu mã SHA-256. Các mã băm trong ví dụ chỉ áp dụng cho tệp nén này. Mỗi lần dự đoán mới có bản kê khai riêng.

```python
from hashlib import sha256
from zipfile import ZipFile

expected = dict(line.split() for line in """
calibrated_entropy.npy 5f295cd1cc6da37f2af90d6e3573174773ce4fbe591e11a2f20d14204cc7427a
calibrated_entropy_preview.png e90c712e666444c641315063c8cb776a6f78f5982cb8d6af3b19c57ba6228532
confidence.npy 06a2fb0d2b9fa502e6604fe939ba75244f98cff0e0a6bf0f93d8d73186eead46
confidence_preview.png 9369049bf27167d22368d15809c9832a8473d8a66c0b0eaf981b3a35110693c3
entropy.npy bc938dfe8d81e8c9b3c1ebafb3630199083fea7738b94dcabe44c48f8c500eea
entropy_preview.png 4e99dce0efc6250d18841292d661ecb47e02858e784f33ba7e024104bda75583
input_resized.png ba91a6e63f47be2761689b5434f4abb1b5828d8bdb040392eef88fd3434c8166
mask_color.png 2cdd5bc6ef1c4a0c531f6bc59656395d83f4ab5c21f98c89b53b84d50a472669
mask_ids.png 79552072763fa0ebe1ad354c7c6359bcf9ced542bd735a61dfe0db4b276e1511
overlay.png 2c6396b1dd3a277ff9dad3475fe8bc1b209f0862efe5baa3eb6ef89afa521787
result.json fd09a391e4457397f8142f72b0f02a49e3159a93ff7da39c98f44f027d891ea6
terrain_concern.npy 5f8fff858b08c3b2661945845da3b50b3f5e3bec058f653773852a1c040e2127
terrain_concern_preview.png 6e7bf0a59017732b2a7bcf164459a4470e9e24474752960aee50ecd33921737f
""".strip().splitlines())

with ZipFile("E1.73-results.zip") as archive:
    names = archive.namelist()
    if len(names) != len(expected) or set(names) != set(expected):
        raise SystemExit("Tên tệp bị trùng hoặc không khớp")
    for name, digest in expected.items():
        if sha256(archive.read(name)).hexdigest() != digest:
            raise SystemExit(f"Sai mã băm: {name}")
print("Đã xác minh đủ 13 tệp")
```

## 5.7.5 Thời lượng tác vụ và thời gian chờ của người dùng {#part-5-7-5}

Ở lần chạy **E1.72** trước đó, thời gian khởi động dài hơn thời gian chạy. Các mốc ECS dưới đây thuộc cùng một tác vụ. [Khoảng thời gian trong nhật ký E1.73](../5.6-configure-cloudwatch/#part-5-6-3) thuộc lần chạy khác nên cộng hai số đo sẽ cho kết quả sai lệch.

| Khoảng thời gian | Cách tính | Ý nghĩa |
|---|---|---|
| Khởi động ECS | `startedAt − createdAt` | E1.72 mất 41,267 giây trước RUNNING. |
| Thời gian task chạy | `stoppedAt − startedAt` | E1.72 mất 31,679 giây gồm cả dừng. |
| Vòng đời task | `stoppedAt − createdAt` | Tổng cộng 72,946 giây với E1.72. |
| Người dùng chờ | Lúc xác minh xong trừ lúc nhấn chạy. | Gồm tải ảnh, tiếp nhận, hỏi tiến độ và nhận kết quả. |

Siêu dữ liệu tách thời gian nạp mô hình (`model_load_seconds`) khỏi thời gian chuẩn bị ảnh, dự đoán và hậu xử lý (`single_warm_forward_and_postprocess_seconds`). Hai trường này không bao gồm thời gian tải ảnh lên, cấp tài nguyên, truy vấn trạng thái hoặc tải kết quả về. Các mốc hiện có chưa đủ để xác định tổng thời gian chờ trên trình duyệt hay kết luận AWS nhanh hơn Local.

**Tài liệu nền E1.72**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [services/research_v1/api/handler.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/api/handler.py)
