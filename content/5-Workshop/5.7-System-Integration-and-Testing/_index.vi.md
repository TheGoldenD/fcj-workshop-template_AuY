---
title: "Tích hợp và kiểm thử hệ thống"
weight: 7
chapter: false
pre: " <b> 5.7. </b> "
---

**Trong trang này:** [Local](#part-5-7-2) · [AWS](#part-5-7-3) · [Kết quả](#part-5-7-4) · [Hiệu chỉnh](#part-5-7-5) · [Kiểm thử](#part-5-7-6) · [Thời gian](#part-5-7-7) · [Độ chính xác](#part-5-7-8)

## 5.7.1 Chuẩn bị một phép so sánh có thể lặp lại {#part-5-7-1}

Dùng cùng một ảnh cho hai lượt: **Local** (L1) và **AWS On-demand** (C1) nếu có quyền truy cập. Ghi kích thước ảnh gốc, mã băm, phiên bản ứng dụng và phiên bản mô hình. Giữ nguyên tệp gốc. Nếu chỉ có ảnh minh họa, hãy dùng chúng để tập đối chiếu và đánh dấu các ca chưa tự chạy là chờ kiểm thử.

## 5.7.2 Chạy lượt đối chứng ở chế độ Local {#part-5-7-2}

1. Trong **Local**, chọn ảnh JPEG hoặc PNG không quá 10 MiB và không quá 4.096 pixel mỗi chiều.
2. Kiểm tra vùng cắt giữa ảnh rồi chọn **Phân tích AI**. Giữ lại mặt nạ gốc để đối chiếu.

### Chạy thử trên CPU

![Chọn Local rồi bấm “Chọn ảnh trên máy” hoặc kéo ảnh vào vùng tải lên.](../../../images/5-Workshop/demo/frame-9.jpg)

*Hình 5.7.1. Chọn Local rồi bấm “Chọn ảnh trên máy” hoặc kéo ảnh vào vùng tải lên.*

![Kiểm tra ảnh Mars.jpg kích thước 1024 × 1024 trước khi phân tích.](../../../images/5-Workshop/demo/frame-6.jpg)

*Hình 5.7.2. Kiểm tra ảnh Mars.jpg kích thước 1024 × 1024 trước khi phân tích.*

![Khi SegFormer-B0 chạy trên CPU, nút phân tích chuyển sang trạng thái “Đang phân tích”.](../../../images/5-Workshop/demo/frame-7.jpg)

*Hình 5.7.3. Khi SegFormer-B0 chạy trên CPU, nút phân tích chuyển sang trạng thái “Đang phân tích”.*

Chọn hai điểm trên ảnh đã đổi kích thước: một điểm trong vùng đồng nhất và một điểm trên đường biên. Ghi lại tọa độ để đối chiếu đúng vị trí trên kết quả AWS.

## 5.7.3 Chạy một yêu cầu AWS On-demand {#part-5-7-3}

**Kiểm tra hạn mức trước khi gửi.** Cả nhóm dùng chung hạn mức ngày. Ảnh đã được chấp nhận vẫn tính lượt dù mô hình gặp lỗi.

1. Nếu đã gửi ảnh này, hãy dùng lại mã tác vụ. Bỏ qua bước 2–3 và mở kết quả trước đó.
2. Nếu chưa gửi, chọn **AWS Cloud · On-demand**, đăng nhập qua Cognito và kiểm tra ảnh xem trước. Nếu hệ thống báo bận, chờ tác vụ trước dừng.
3. Chọn **Phân tích AI** một lần. Giữ tab mở và ghi mã tác vụ vào ghi chú riêng. Khi giao diện hiện **13/13**, tải tệp ZIP.

### Đăng nhập và theo dõi tác vụ AWS

![Trong phiên AWS Cloud, chọn “Đăng nhập AWS Cognito” để bắt đầu xác thực.](../../../images/5-Workshop/demo/frame-5.jpg)

*Hình 5.7.4. Trong phiên AWS Cloud, chọn “Đăng nhập AWS Cognito” để bắt đầu xác thực.*

![Biểu mẫu đăng nhập Cognito. Thông tin tài khoản đã được che.](../../../images/5-Workshop/demo/cognito.jpg)

*Hình 5.7.5. Biểu mẫu đăng nhập Cognito. Thông tin tài khoản đã được che.*

![Sau khi gửi ảnh, giữ nguyên tab để theo dõi trạng thái tác vụ. Mã tác vụ đã được che.](../../../images/5-Workshop/demo/aws-job.jpg)

*Hình 5.7.6. Sau khi gửi ảnh, giữ nguyên tab để theo dõi trạng thái tác vụ. Mã tác vụ đã được che.*

Giao diện kiểm tra tiến độ khoảng 5 giây một lần trong tối đa 840 giây. Nếu trình duyệt hết thời gian chờ, hãy tra mã tác vụ cũ và tác vụ ECS tương ứng trước khi thử lại. Tác vụ có thể đã hoàn tất dù trình duyệt chưa nhận được cập nhật cuối.

## 5.7.4 Đọc các lớp kết quả {#part-5-7-4}

| Tệp hoặc lớp ảnh | Câu hỏi cần trả lời |
|---|---|
| `input_resized.png` | Hai lượt có cùng mốc địa hình và vùng đệm không? Căn chỉnh trước khi so từng pixel. |
| `mask_ids.png` | Mô hình gán lớp nào? Đọc mã số nguyên để đếm pixel. |
| `mask_color.png` và `overlay.png` | Biên dự đoán đi theo ranh giới thật hay bóng đổ? Thay độ trong suốt để xem cả hai lớp. |
| `confidence.npy` | Lớp đứng đầu nhận bao nhiêu xác suất sau hiệu chỉnh? |
| `entropy.npy` và `calibrated_entropy.npy` | Vùng nào có xác suất phân tán giữa các lớp? So hai bản đồ trước và sau hiệu chỉnh nhiệt độ. |
| `terrain_concern.npy` | Trọng số địa hình kết hợp với độ bất định đã hiệu chỉnh ra sao? Lớp minh họa này không chứng nhận an toàn tuyến đường. |

Mở ảnh gốc cạnh lớp phủ. Tại hai điểm đã chọn ở lượt Local, điều chỉnh độ trong suốt và so nhãn dự đoán với bản đồ độ tin cậy và entropy. Nếu các mốc không trùng nhau, hãy kiểm tra cách cắt ảnh và thêm vùng đệm trước.

### So sánh kết quả AWS và Local

![Giao diện AWS xác nhận 13/13 tệp. Chọn “Phân đoạn” để đối chiếu mặt nạ với ảnh gốc.](../../../images/5-Workshop/demo/aws-mask.jpg)

*Hình 5.7.7. Giao diện AWS xác nhận 13/13 tệp. Chọn “Phân đoạn” để đối chiếu mặt nạ với ảnh gốc.*

![Trên AWS, kéo thanh chia ở lớp “Mức lưu ý” để đối chiếu vùng đá với ảnh gốc.](../../../images/5-Workshop/demo/frame-3.jpg)

*Hình 5.7.8. Trên AWS, kéo thanh chia ở lớp “Mức lưu ý” để đối chiếu vùng đá với ảnh gốc.*

![Trên Local, đối chiếu lớp “Mức lưu ý” rồi mở thẻ “Đánh giá” để bắt đầu hiệu chỉnh.](../../../images/5-Workshop/demo/frame-8.jpg)

*Hình 5.7.9. Trên Local, đối chiếu lớp “Mức lưu ý” rồi mở thẻ “Đánh giá” để bắt đầu hiệu chỉnh.*

Pixel có xác suất `[0.50, 0.50, 0, 0]` có entropy chuẩn hóa bằng 0,5. Pixel có xác suất `[0.50, 0.25, 0.25, 0]` có entropy bằng 0,75. Cả hai đều có cùng xác suất lớn nhất. Hãy xem những lớp nào cạnh tranh trước khi kết luận về vùng sáng trên bản đồ entropy.

### Thực hành · Tính lại điểm rà soát

Tại thư mục đã giải nén, mở mảng entropy chưa hiệu chỉnh. Khung 256 × 256 có 65.536 giá trị. Lấy 10% và làm tròn lên được 6.554 pixel. Phép tính sau giữ phần đệm và dùng ngưỡng trong cấu hình E1.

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

Đối chiếu điểm với `uncertainty_top10_mean_entropy` trong `result.json`. Sai số nhỏ có thể do độ chính xác số học. Nếu chênh lệch lớn, kiểm tra xem có dùng nhầm mảng đã hiệu chỉnh, ảnh PNG xem trước hay bộ kết quả của lượt khác không. Khi gần ngưỡng, hãy xem giá trị gốc trước khi kết luận cờ rà soát thay đổi.

## 5.7.5 Ghi lại hiệu chỉnh của người rà soát {#part-5-7-5}

Trong **Local**, chọn vùng dự đoán vượt qua đường biên nhìn thấy trên ảnh. Chọn lớp phù hợp, sửa vùng đó rồi xác nhận. Trước khi tải lại trang, hãy xuất riêng mặt nạ gốc, mặt nạ đã sửa và lịch sử chỉnh sửa.

Lưu mặt nạ gốc và mặt nạ đã sửa vào hai thư mục riêng. Ghi lý do cho một thay đổi, chẳng hạn: “Đường biên dự đoán đi theo bóng đổ thay vì mép đá.” Nếu chưa rõ ranh giới, hãy giữ nguyên và nhờ người khác kiểm tra.

**Kiểm tra tùy chọn:** Lưu hai mặt nạ mã lớp một kênh đã căn chỉnh thành `mask_ids.png` và `corrected_ids.png`. Thay tọa độ bên dưới bằng phạm vi vùng bạn đã sửa. Phép kiểm tra chỉ đạt khi có ít nhất một điểm ảnh thay đổi và mọi thay đổi đều nằm trong vùng này.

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

## 5.7.6 Ca kiểm thử và bằng chứng {#part-5-7-6}

Dùng bảng sau làm kế hoạch kiểm thử. **Đã quan sát** là kết quả của phiên mẫu. Chỉ ghi đạt cho lượt của bạn khi thu thập đủ bằng chứng tương ứng. Hãy mô phỏng các tình huống hết hạn mức và lỗi trong môi trường giả lập.

| Mã | Đầu vào và thao tác | Mong đợi | Bằng chứng hiện có | Trạng thái |
|---|---|---|---|---|
| TC01 | Chọn JPEG hợp lệ ở Local. | Xem trước đúng ảnh. | Ảnh chụp hiển thị Mars.jpg 1024 × 1024. | Đã quan sát |
| TC02 | Chọn tệp văn bản. | Không chạy AI. | Chưa có bản ghi. | Chờ thử |
| TC03 | Chọn ảnh lớn hơn 10 MiB. | Chặn tải lên. | Có giới hạn trong mã. | Chờ thử |
| TC04 | Gửi một ảnh E1.73. | Tác vụ đạt SUCCEEDED. | Log worker báo thành công. | Đã quan sát |
| TC05 | Đọc khi chưa đăng nhập. | Từ chối, không trả dữ liệu. | Chưa có phản hồi lưu lại. | Chờ thử |
| TC06 | Mô phỏng đã nhận 10 lượt rồi xin thêm. | 429, không tạo task. | Có quy tắc trong mã. | Chờ thử |
| TC07 | Sửa một vùng xác định. | Chỉ vùng đó đổi. | Cần so pixel. | Chờ thử |
| TC08 | Tải kết quả AWS. | Mở được ZIP có 13 tệp riêng biệt. | Danh sách E1.73. | Đã quan sát |
| TC09 | Đối chiếu ARN sau khi hoàn tất. | ECS `STOPPED`, lượt chạy `FINISHED`. | Ảnh cluster rảnh chưa đủ. | Cần xác minh |
| TC10 | So mã băm của gói đã lưu. | Khớp 13 tệp. | E1.73 ghi nhận 13/13. | Đã quan sát |

Bộ kết quả gồm bốn tệp ảnh, bốn mảng NumPy, bốn ảnh xem trước và một tệp JSON. Không tính các bản sửa thủ công hay bản kê riêng trên S3 vào bộ này.

### Xác minh bộ kết quả E1.73 On-demand

Bài thực hành ghi nhận một tác vụ E1.73 thành công tại Sydney ngày 30/12/2026. Mã băm của 13 tệp khớp với bản kê `completed.json`. Chỉ dùng danh sách mẫu cho bộ tệp đã lưu đó. Với lượt mới, hãy dùng bản kê của **chính tác vụ bạn vừa chạy**.

Nếu có tệp ZIP gốc, hãy lưu đoạn mã thành `verify.py` trong cùng thư mục rồi chạy `python3 verify.py`. Chương trình đọc trực tiếp tệp nén, kiểm tra tên tệp và báo tệp đầu tiên có mã băm không khớp.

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

## 5.7.7 Đối chiếu thời gian khởi động, xử lý và chờ kết quả {#part-5-7-7}

Dùng cùng một mã tác vụ và múi giờ khi tính thời gian. Bảng dưới ghi số liệu của phiên **E1.72** trước đó. Hãy so các khoảng trong cùng phiên. Nhật ký E1.73 ở mục 5.6 chỉ ghi một phần của tác vụ khác.

| Khoảng thời gian | Cách tính | Ý nghĩa |
|---|---|---|
| Khởi động ECS | `startedAt − createdAt` | E1.72 mất 41,267 giây trước RUNNING. |
| Thời gian task chạy | `stoppedAt − startedAt` | E1.72 mất 31,679 giây gồm cả dừng. |
| Vòng đời task | `stoppedAt − createdAt` | Tổng cộng 72,946 giây với E1.72. |
| Người dùng chờ | Lúc xác minh xong trừ lúc nhấn chạy. | Gồm tải ảnh, tiếp nhận, hỏi tiến độ và nhận kết quả. |

Khi so sánh Local với AWS, hãy đo từ cùng thao tác nhấn nút đến khi xác minh xong cùng loại kết quả. Dùng đúng ảnh và phiên bản mô hình. Ghi riêng lần chạy đầu để thời gian khởi động không làm sai lệch các lần sau.

### So sánh thời gian mô hình với thời gian người dùng chờ

Tìm `model_load_seconds` và `single_warm_forward_and_postprocess_seconds` trong metadata kết quả nếu có. Trường đầu mô tả khởi tạo mô hình. Trong `predict.py`, đồng hồ của trường sau bắt đầu trước khi chuẩn bị ảnh và kết thúc sau khi tính các bản đồ dự đoán. Thời gian này chưa gồm tải ảnh lên từ trình duyệt hay tải ZIP về. Ghi rõ phạm vi từng khoảng khi lập bảng hiệu năng.

Nếu thời gian mô hình của hai lượt gần nhau nhưng một lượt khiến người dùng chờ lâu hơn, hãy xem khoảng từ lúc gửi đến khi task bắt đầu. Sau đó so khoảng từ lúc worker báo thành công đến lần trình duyệt đọc được kết quả. Hai kiểm tra này giúp phân biệt chậm khởi động với chậm phát hiện kết quả đã có.

## 5.7.8 Đọc kết quả đánh giá mô hình {#part-5-7-8}

Với một lớp, đếm số điểm ảnh đúng (TP), gán thừa (FP) và bỏ sót (FN). Nếu có 80 điểm đúng, 10 điểm thừa và 20 điểm bị bỏ sót thì **IoU = 80 / (80 + 10 + 20) ≈ 0,727**. Lấy trung bình IoU của các lớp hợp lệ để tính mIoU. Khi đánh giá, hãy dùng nhãn đã được kiểm tra độc lập.

Theo thẻ mô hình, mIoU của E1 là **0,831145** trên tập xác thực và **0,769658** trên tập `test_min3` trước đó. Nhóm dùng tập xác thực để chọn mô hình. Hai điểm này không cho biết hiệu quả của việc sửa nhãn. Để đánh giá, hãy đối chiếu mặt nạ gốc và mặt nạ đã sửa với cùng một bộ nhãn độc lập.

**Kết quả cần nộp:** Ghi phiên bản ảnh, kết quả đối chiếu bộ tệp, trạng thái tác vụ và một đường biên có chú thích. Giải thích cờ rà soát có giúp bạn tìm ra vấn đề hay không. Mã băm khớp xác nhận bạn nhận đúng tệp, còn độ chính xác của nhãn cần được kiểm tra trên ảnh.

**Tài liệu nền E1.72**

- [frontend/e1-offline/dual/README.md](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/frontend/e1-offline/dual/README.md)
- [services/research_v1/api/handler.py](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/27c7a0f6c24e2690e6841b7ed3190295dad67736/services/research_v1/api/handler.py)
