---
title: "Bản đề xuất"
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# MarsTriage AI
## Phân vùng địa hình sao Hỏa có xét đến độ bất định trên AWS

![Ảnh minh họa địa hình sao Hỏa](../../images/2-Proposal/mars-triage-terrain.jpg)

*Nguồn ảnh: NASA/JPL-Caltech — Martian Terrain as Viewed in AI4Mars.*

### 1. Tóm tắt điều hành

Nếu chỉ đủ thời gian kiểm tra một trong năm ảnh do xe tự hành trên sao Hỏa gửi về, **người đánh giá nên mở ảnh nào trước?** MarsTriage AI dùng SegFormer-B0 để phân vùng địa hình và làm nổi bật những vùng mà mô hình chưa chắc chắn. Người đánh giá có thể đối chiếu dự đoán với ảnh gốc và lưu bản chỉnh sửa riêng mà không ghi đè mặt nạ ban đầu.

Trong thử nghiệm trên tập phát triển, quy tắc sàng lọc đã chọn **145 trong 690 ảnh (21,01%)**. Danh sách này chứa **44,53% tổng số ảnh có tỷ lệ lỗi từ 5% trở lên**. Nếu chọn ngẫu nhiên cùng số lượng ảnh, tỷ lệ thu được trung bình sẽ vào khoảng 21%. Nhóm vẫn cần đo xem người đánh giá thực sự sửa được bao nhiêu lỗi trong cùng một khoảng thời gian.

**Tình trạng dự án.** Nhóm đã chạy mô hình trên CPU và thử quy trình đánh giá tại máy cá nhân. Đợt thử nghiệm AWS tại Sydney vẫn đang tạm dừng. Trước khi xác nhận hệ thống đã hoạt động từ đầu đến cuối trên AWS, nhóm cần thực hiện một lượt chạy mới đáp ứng các điều kiện ở mục 8.

### 2. Phát biểu vấn đề

#### Vấn đề hiện tại

Mô hình gán một lớp địa hình cho từng điểm ảnh. Chẳng hạn, mô hình có thể nhầm một mảng đá nền với một tảng đá lớn. Đường biên trên ảnh phân vùng có thể trông rất rõ dù mô hình chưa chắc chắn. Ngược lại, mô hình cũng có thể dự đoán sai với độ tin cậy cao. Kiểm tra toàn bộ ảnh tốn thời gian, còn bỏ qua mọi ảnh không bị gắn cờ sẽ khiến một số lỗi lọt qua.

#### Giải pháp

Mô hình dự đoán bốn lớp địa hình trong bộ dữ liệu AI4MARS của NASA: đất, đá nền, cát và đá lớn. Với mỗi ảnh, mô hình tạo một mặt nạ phân vùng và một bản đồ độ bất định. Hệ thống dùng một điểm số để xếp thứ tự ảnh trong danh sách, còn bản đồ giúp người đánh giá xác định vùng cần xem kỹ.

**Ví dụ: đá nền hay đá lớn?** Người đánh giá thấy một vùng được gán nhãn đá lớn. Khi đối chiếu lớp phủ với ảnh gốc, họ nhận ra vùng đó thuộc một mảng đá nền. Họ sửa nhãn và xuất tệp hiệu chỉnh có liên kết với ảnh đầu vào, dự đoán ban đầu và phiên bản mô hình. Họ cũng có thể duyệt mặt nạ đúng hoặc từ chối kết quả cần xem xét thêm.

Ảnh có điểm dưới ngưỡng vẫn có thể chứa lỗi. Nhóm sẽ kiểm tra ngẫu nhiên một số ảnh trong nhóm này. Nguyên mẫu phục vụ nghiên cứu địa hình, không dùng để điều khiển xe tự hành.

**Câu hỏi nghiên cứu:** với cùng số ảnh cần kiểm tra, việc ưu tiên theo độ bất định giúp người đánh giá sửa thêm bao nhiêu lỗi so với chọn ảnh ngẫu nhiên?

#### Lợi ích và tỷ suất hoàn vốn (ROI)

Nhóm sẽ lập hai danh sách có cùng số ảnh từ tập dữ liệu dành riêng cho đánh giá. Một danh sách ưu tiên ảnh có độ bất định cao, danh sách còn lại chọn ảnh ngẫu nhiên. Người đánh giá ghi lại thời gian làm việc. Nhóm đối chiếu từng mặt nạ với nhãn tham chiếu trước và sau khi chỉnh sửa.

| Câu hỏi | Cách đo |
| --- | --- |
| Danh sách ưu tiên có giúp phát hiện thêm lỗi không? | So sánh tỷ lệ ảnh có nhiều lỗi được phát hiện khi kiểm tra cùng số ảnh. |
| Người đánh giá có sửa được nhiều lỗi hơn không? | Lấy số điểm ảnh sửa đúng trừ số điểm ảnh bị sửa sai, rồi chia cho số giờ đánh giá. |
| Những lỗi nào vẫn bị bỏ sót? | Đo tỷ lệ lỗi theo từng lớp địa hình trong mẫu ảnh không bị gắn cờ, đặc biệt là lớp đá lớn. |
| Mỗi kết quả có chi phí bao nhiêu? | Chia tổng chi phí thử nghiệm, kể cả các lần chạy lỗi, cho số tác vụ đã xác minh đủ 13 tệp. |

Thử nghiệm này giúp đánh giá hiệu quả của việc ưu tiên ảnh. Để tính tỷ suất hoàn vốn, nhóm còn cần đo thời gian tiết kiệm được, đơn giá nhân công và chi phí vận hành thực tế.

### 3. Kiến trúc giải pháp

Người đánh giá đăng nhập, tải lên một ảnh từ xe tự hành và xem lớp phủ địa hình ngay trong thẻ trình duyệt hiện tại. Trình duyệt gửi và nhận tệp trực tiếp qua Amazon S3. Review API quản lý tác vụ và cấp quyền truy cập mà không cần chờ mô hình chạy xong.

#### Kiến trúc AWS đề xuất

![Review API gọi hàm điều phối để gửi mã tác vụ vào SQS và khởi chạy một tác vụ suy luận trên Fargate.](../../images/2-Proposal/mars-triage-aws-architecture.webp)

[Xem sơ đồ kiến trúc ở kích thước gốc](../../images/2-Proposal/mars-triage-aws-architecture.webp)

Nhóm đề xuất triển khai tại khu vực Châu Á Thái Bình Dương (Sydney), ap-southeast-2. Các mũi tên từ 1 đến 9 mô tả một lượt xử lý ảnh. Đường nét chấm thể hiện quy trình giám sát thời gian chạy độc lập.

#### Quy trình hoạt động end-to-end

![Trình duyệt báo đã tải ảnh lên S3. Review API xác minh phiên bản ảnh, sau đó hàm điều phối gửi mã tác vụ vào SQS và khởi chạy Fargate. Tiến trình suy luận đọc ảnh từ S3 và ghi 13 tệp kết quả.](../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

[Xem sơ đồ quy trình ở kích thước gốc](../../images/2-Proposal/mars-triage-end-to-end-workflow.webp)

**Thành phần nào khởi chạy tiến trình suy luận?** Hàm điều phối thực hiện hai lệnh riêng: gửi mã tác vụ vào Amazon SQS (6), sau đó gọi `RunTask` của ECS (7). Việc tải ảnh lên S3 không tự khởi chạy tiến trình.

1. **Đăng nhập.** Người đánh giá chọn ảnh PNG hoặc JPEG rồi đăng nhập qua Amazon Cognito bằng OAuth 2.0 với PKCE. Giao diện nhận mã truy cập để gọi API.
2. **Tạo tác vụ.** Trình duyệt gửi JWT đến Amazon API Gateway. Sau khi API Gateway xác thực mã, hàm Lambda Review API kiểm tra quyền của người dùng, lưu bản ghi vào DynamoDB rồi trả về mã tác vụ và URL có chữ ký để tải ảnh lên S3.
3. **Truyền tệp trực tiếp.** Trình duyệt tải ảnh lên S3 bằng URL có chữ ký cho phương thức `PUT` rồi báo cho Review API biết ảnh đã tải xong. Mũi tên ngược chiều thể hiện bước tải về sau khi có kết quả, khi đó trình duyệt dùng URL có chữ ký cho phương thức `GET`.
4. **Xác minh phiên bản ảnh.** Review API gọi `HeadObject` của S3 để kiểm tra tệp đã tải lên, sau đó lưu mã phiên bản và mã băm SHA-256. Tiến trình suy luận phải đọc đúng phiên bản này, kể cả khi người dùng tải ảnh mới lên cùng một khóa S3.
5. **Kiểm tra điều kiện chạy.** Review API gọi bất đồng bộ hàm Lambda điều phối. Hàm này kiểm tra trạng thái tác vụ, khóa thực thi, hạn mức ngày và tín hiệu định kỳ của hàm giám sát trong DynamoDB. Nếu bất kỳ điều kiện nào không đạt, hàm không khởi chạy tác vụ.
6. **Đưa mã tác vụ vào hàng đợi.** Hàm điều phối gửi mã tác vụ đến Amazon SQS. Ảnh vẫn nằm trên S3. SQS chuyển các thông báo gặp lỗi nhiều lần sang hàng đợi lỗi (DLQ).
7. **Khởi chạy tiến trình suy luận.** Hàm điều phối gọi `RunTask` của Amazon ECS để chạy một tác vụ trên AWS Fargate. Tác vụ lấy ảnh container RC8 từ kho riêng trên Amazon ECR. Trong lúc container khởi động, mã tác vụ vẫn nằm trong SQS.
8. **Đọc hàng đợi.** Tiến trình suy luận truy vấn SQS để lấy mã tác vụ rồi cập nhật DynamoDB có điều kiện để nhận quyền xử lý. Thao tác này ngăn thông báo trùng ghi đè dự đoán đã hoàn tất.
9. **Chạy mô hình.** Tiến trình đọc đúng phiên bản ảnh đã xác minh trên S3, chạy SegFormer-B0 rồi lưu 13 tệp kết quả, gồm mặt nạ phân vùng, ảnh chồng lớp và bản đồ độ bất định. Tiến trình cập nhật trạng thái tác vụ trong DynamoDB trước khi xác nhận đã xử lý thông báo SQS.

**Xem kết quả.** Giao diện định kỳ hỏi Review API về trạng thái tác vụ. Khi tác vụ hoàn tất, API kiểm tra quyền sở hữu rồi cấp liên kết tải xuống. Trình duyệt tải đủ 13 tệp từ S3, kiểm tra mã băm và hiển thị lớp phủ. Người đánh giá có thể lưu bản hiệu chỉnh riêng mà không thay đổi dự đoán ban đầu.

**Giám sát thời gian chạy.** Mỗi phút, EventBridge gọi hàm Lambda giám sát. Hàm này ghi tín hiệu định kỳ vào DynamoDB. Khi phát hiện tác vụ đã chạy ít nhất 630 giây (10 phút 30 giây), hàm gửi yêu cầu `StopTask`. Tại mốc đó, tác vụ còn 90 giây trong ngân sách 12 phút. Vì hàm kiểm tra theo lịch, nhóm cần ghi nhận thời điểm tác vụ thực sự dừng.

#### Các dịch vụ AWS sử dụng

| Thành phần | Chức năng |
| --- | --- |
| Amazon Cognito và Amazon API Gateway | Cognito xử lý đăng nhập bằng OAuth 2.0 với PKCE. API Gateway xác thực JWT cho từng yêu cầu cần phân quyền. |
| AWS Lambda | Tách Review API, hàm điều phối và hàm giám sát thời gian chạy thành ba hàm riêng. |
| Amazon DynamoDB | Lưu chủ sở hữu, trạng thái tác vụ, khóa thực thi, hạn mức ngày và tín hiệu giám sát. |
| Amazon S3 | Lưu ảnh đầu vào có phiên bản và 13 tệp kết quả. Trình duyệt truyền tệp qua URL có chữ ký. |
| Amazon SQS | Chỉ lưu mã tác vụ. Chuyển thông báo lỗi nhiều lần sang hàng đợi lỗi. |
| Amazon ECS trên AWS Fargate và Amazon ECR | Amazon ECR lưu ảnh container RC8 trong kho riêng. Amazon ECS chạy tiến trình suy luận trên Fargate trong Amazon VPC. |
| Amazon EventBridge và Amazon CloudWatch Logs | EventBridge gọi hàm giám sát mỗi phút. CloudWatch Logs thu thập nhật ký của các hàm Lambda và tác vụ ECS. |
| AWS IAM | Cấp vai trò riêng cho từng hàm và tiến trình suy luận. |

#### Thiết kế thành phần theo AWS Well-Architected

- **Phân quyền:** chặn truy cập công khai vào S3 và kiểm tra chủ sở hữu trước khi cấp liên kết. Dùng tài khoản thứ hai để xác nhận không thể tải tệp của người khác.
- **Khôi phục:** dùng thao tác ghi có điều kiện trên DynamoDB để tránh xử lý trùng. Nếu tiến trình dừng khi chưa ghi đủ tệp, không công bố kết quả dở dang. Kiểm tra bản ghi tác vụ và nhật ký trước khi thử lại.
- **Vận hành:** đối chiếu mã tác vụ từ API đến nhật ký xử lý. Kiểm tra tín hiệu giám sát trước khi chạy và xác nhận tác vụ quá hạn thực sự dừng sau khi hệ thống gửi yêu cầu.

### 4. Triển khai kỹ thuật

#### Các giai đoạn triển khai

1. **Chuẩn bị dữ liệu.** Chia dữ liệu theo địa điểm và chặng di chuyển của xe tự hành. Kiểm tra ảnh trùng giữa các tập và bỏ qua điểm ảnh không có nhãn khi chấm điểm.
2. **Chọn mô hình.** So sánh các mô hình trên tập xác thực. Tính mIoU bằng cách lấy trung bình tỷ lệ diện tích giao trên diện tích hợp giữa vùng dự đoán và vùng tham chiếu của từng lớp. Báo cáo riêng kết quả của lớp đá lớn.
3. **Đặt quy tắc sàng lọc.** Lấy trung bình 10% giá trị entropy chuẩn hóa cao nhất trên toàn bộ đầu ra trước khi hiệu chỉnh, kể cả vùng đệm. Gắn cờ nếu điểm đạt từ `0.5229944672944172` trở lên. Giữ nguyên quy tắc này khi đánh giá, tách biệt với độ tin cậy đã hiệu chỉnh theo nhiệt độ.
4. **Kiểm tra tại máy cá nhân.** Chạy mô hình trên CPU, so sánh mặt nạ, ảnh chồng lớp và bản đồ độ bất định với kết quả tham chiếu. Lưu bản hiệu chỉnh và xác nhận dự đoán gốc không thay đổi.
5. **Kiểm tra trên AWS sau khi được phê duyệt.** Ghi lại mã tác vụ, phiên bản ảnh, thông báo trong hàng đợi, ARN của tác vụ ECS và mã băm các tệp đầu ra cho cùng một ảnh. Gửi lại xác nhận tải lên và kiểm tra rằng không có tác vụ thứ hai khởi chạy. Khi thử nghiệm quá hạn, đối chiếu nhật ký giám sát với thời điểm ECS thực sự dừng tác vụ.

#### Người đánh giá nhận được gì?

Với mỗi ảnh đầu vào, tiến trình chạy E1 tạo **13 tệp kết quả**. Người đánh giá có thể xem lớp phủ và bản đồ độ bất định trước. Các tệp còn lại giúp nhóm đối chiếu dự đoán và kiểm tra các giá trị hiển thị trên giao diện.

| Nhóm kết quả | Số tệp | Mục đích |
| --- | ---: | --- |
| Ảnh đã đổi kích thước, mặt nạ mã lớp, mặt nạ màu và ảnh chồng lớp | 4 | Đối chiếu nhãn dự đoán với ảnh mà mô hình đã xử lý. |
| Mảng entropy gốc và ảnh xem trước | 2 | Xem các giá trị độ bất định dùng để ưu tiên ảnh. |
| Độ tin cậy và entropy sau hiệu chỉnh, mỗi loại gồm một mảng và một ảnh xem trước | 4 | Xem độ tin cậy mà không thay đổi quy tắc sàng lọc. |
| Mảng chỉ số địa hình cần chú ý và ảnh xem trước | 2 | Khảo sát ảnh hưởng của trọng số từng lớp. Chỉ số này không đánh giá mức độ an toàn. |
| Siêu dữ liệu kết quả | 1 | Đối chiếu kết quả với mô hình và cấu hình xử lý. |

Bản chỉnh sửa của người đánh giá nằm ngoài 13 tệp này. Nhóm lưu riêng nhãn tham chiếu, dự đoán và bản chỉnh sửa. Mỗi lần đánh giá cần ghi lại mã tác vụ, phiên bản ảnh, mã băm mô hình và quyết định để người khác có thể kiểm tra lại.

#### Yêu cầu kỹ thuật

**Cấu hình suy luận.** Nhóm đóng gói mô hình SegFormer-B0 E1 với đầu vào 256 × 256 điểm ảnh vào bản dựng container RC8 trong kho riêng. Tác vụ ECS dự kiến chạy trên AWS Fargate với Linux ARM64, 2 vCPU và 4 GiB bộ nhớ. Trước khi thử nghiệm tại Sydney (`ap-southeast-2`), nhóm cần rà soát kế hoạch Terraform, ghi lại mã băm của ảnh container và kiểm tra kết nối đến ECR, SQS, S3, DynamoDB và CloudWatch Logs.

**Kiểm tra trước khi phát hành.** Nhóm chạy kiểm thử đơn vị và so sánh kết quả trong container với kết quả tham chiếu tại máy cá nhân trước khi duyệt bản dựng. Ghi lại mã commit Git cùng mã băm trên ECR. Giữ mã băm và định nghĩa tác vụ của phiên bản trước để có thể khôi phục nếu kết quả khác nhau. Bản dựng thành công không tự động cho phép chạy trên AWS.

**Phạm vi bằng chứng:** giao diện trong tài liệu hiển thị kết quả đã lưu từ Sydney. Ảnh chụp cấu hình AWS cho thấy một hàm Lambda có giới hạn chạy đồng thời bằng 0. Các ảnh này chưa chứng minh E1 vừa chạy thành công trên AWS. [Ghi chú về điều kiện triển khai](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#deployment-readiness) nêu các kiểm tra còn lại về quyền dùng khóa mã hóa, thao tác ghi bị trễ và khả năng khôi phục.

### 5. Lộ trình và cột mốc

Mỗi mốc trong kế hoạch ban đầu có một đầu ra cụ thể. Các ngày dưới đây không phải ngày nghiệm thu thực tế.

| Thời gian dự kiến năm 2026 | Hạng mục | Bằng chứng cần có |
| --- | --- | --- |
| 06–12/11 | Dữ liệu và thiết kế | Cách chia dữ liệu, phạm vi và sơ đồ kiến trúc |
| 13–22/11 | Mô hình và quy tắc sàng lọc | Kết quả xác thực và ngưỡng đã chốt |
| 23/11–02/12 | Tích hợp AWS | Sau khi được duyệt, đối chiếu mã tác vụ với phiên bản tệp S3, ARN của tác vụ ECS và 13 tệp đầu ra. Nếu chưa được duyệt, liệt kê các bước còn chờ kiểm tra. |
| 03–09/12 | Giao diện và kiểm thử | Bản hiệu chỉnh đã xuất, kết quả thử lại và thời gian xử lý |
| 10–15/12 | Trình diễn và bàn giao | Bản chạy thử có thể tái hiện, bảng chi phí và biên bản dọn dẹp |

Nhóm học máy phụ trách mô hình và đánh giá. Người triển khai AWS xác nhận cấu hình và thu thập bằng chứng vận hành. Nhóm giao diện kiểm tra thao tác trên trình duyệt. Trưởng nhóm rà soát kết quả trước khi cho phép thử nghiệm trên AWS.

### 6. Ước tính ngân sách

**Hạn mức thử nghiệm.** Nhóm dự kiến chỉ chạy một tác vụ tại một thời điểm, dành 12 phút cho mỗi tác vụ và giới hạn 10 lượt mỗi ngày (UTC+7). Trong 30 ngày, nhóm có thể xử lý 300 ảnh. Nếu mỗi tác vụ chạy đủ 12 phút, tổng thời gian là 60 giờ tác vụ, chưa tính các lần thử lại.

**Thời gian chạy thử.** Với cùng 300 ảnh và một tác vụ cho mỗi ảnh, tổng thời gian là 5 giờ nếu mỗi tác vụ chạy 60 giây, 10 giờ nếu chạy 120 giây và 25 giờ nếu chạy 300 giây. Nhóm đo từ lúc khởi chạy đến khi tác vụ dừng hẳn, kể cả lúc khởi động. Đây là số giờ sử dụng ước tính, chưa phải chi phí trên hóa đơn.

**Kịch bản mở rộng.** [Mô phỏng chi phí của dự án](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#local-performance-and-cost) giả định **1.000 tác vụ mỗi ngày trong 30 ngày**, lưu dữ liệu trong 30 ngày và chạy một tác vụ Fargate cho mỗi ảnh với 2 vCPU và 4 GiB bộ nhớ. Mô phỏng dùng đơn giá minh họa cho khu vực Sydney. Thời gian khởi động, xử lý và kết thúc tác vụ ảnh hưởng trực tiếp đến chi phí.

| Thời gian tồn tại của tác vụ | Tổng số giờ tác vụ mỗi tháng | Chi phí ước tính một phần (USD/tháng) |
| --- | --- | --- |
| 60 giây | 500 | 54,10 |
| 120 giây | 1.000 | 103,10 |
| 300 giây | 2.500 | 250,10 |

Ở mức 120 giây, 30.000 lượt xử lý tương ứng với 1.000 giờ tác vụ. Mô phỏng tính chi phí xử lý cùng một số khoản lưu trữ, yêu cầu, hàng đợi, API, cơ sở dữ liệu, thực thi hàm và tiếp nhận nhật ký. Các khoản chưa tính gồm hạ tầng mạng, truyền dữ liệu, lưu ảnh container, xác thực, truy vấn hàng đợi khi không có việc và lưu nhật ký dài hạn. Đây là số liệu mô phỏng, chưa phải hóa đơn hay báo giá đã xác minh theo khu vực.

Trước khi chạy thử, nhóm cần kiểm tra đơn giá trên [AWS Pricing Calculator](https://calculator.aws/), xác nhận người nhận cảnh báo ngân sách và giới hạn số ảnh thử nghiệm. Sau đó, dùng thời gian chạy và hóa đơn thực tế để tính chi phí cho mỗi tác vụ thành công, kể cả các lần thử lại.

### 7. Đánh giá rủi ro

| Rủi ro | Cách phát hiện và xử lý |
| --- | --- |
| Mô hình dự đoán sai với độ tin cậy cao | Kiểm tra ngẫu nhiên các ảnh không bị gắn cờ và thống kê lỗi theo từng lớp địa hình. |
| Danh sách ưu tiên vượt quá thời gian có thể dành cho việc kiểm tra | Ghi số ảnh bị gắn cờ và số phút kiểm tra mỗi ảnh. Nếu nhóm không đủ thời gian, so sánh các ngưỡng khác trên tập xác thực trước đợt đánh giá tiếp theo. |
| Bản chỉnh sửa ghi đè dự đoán gốc | Xuất tệp hiệu chỉnh, sau đó đối chiếu mã băm của dự đoán gốc với giá trị đã lưu. Giữ cả hai phiên bản và lịch sử đánh giá. |
| Kết quả bị trùng hoặc thiếu | Gửi lại thông báo SQS và ngắt tiến trình thử nghiệm. Xác nhận mỗi phiên bản ảnh chỉ có một bộ kết quả hoàn chỉnh và giao diện không hiển thị kết quả dở dang. |
| Tác vụ chạy quá hạn | Dùng tiến trình thử nghiệm chạy chậm. Đối chiếu tín hiệu giám sát, lúc gửi yêu cầu StopTask và thời điểm dừng thực tế. Kiểm tra rằng hàm điều phối không khởi chạy tác vụ mới khi tín hiệu đã quá cũ. |
| Người khác xem được kết quả | Thử bằng tài khoản thứ hai. Từ chối yêu cầu trái phép trước khi cấp liên kết. |
| Kết quả trên AWS khác kết quả tại máy cá nhân | So sánh cùng ảnh đầu vào, mã băm mô hình và các tệp đầu ra. Làm rõ sai khác trước khi nghiệm thu. |
| Tài nguyên tiếp tục phát sinh phí | Kiểm tra tác vụ đang chạy, các phiên bản tệp, nhật ký và tài nguyên mạng. Đối chiếu chi phí sau khi dọn dẹp. |

Nếu chưa được duyệt chạy trên AWS, nhóm có thể trình diễn tại máy cá nhân và ghi rõ đâu là kết quả đám mây đã lưu. Bản trình diễn cục bộ không thay thế được phép thử trên AWS.

### 8. Kết quả kỳ vọng

#### Cải tiến kỹ thuật

**Mốc so sánh mô hình.** E1 đạt mIoU 83,11% trên tập xác thực, nhỉnh hơn E0 ở mức 83,04%. Trên tập kiểm thử chính (`test_min3`), E1 đạt 76,97%, còn DeepLabV3+ đạt 83,35%. Riêng lớp đá lớn, IoU của E1 là 22,88%. Nhóm giữ E1 cho thí nghiệm sàng lọc theo quy tắc chọn mô hình trên tập xác thực và báo cáo cả kết quả tốt hơn của DeepLabV3+ trên tập kiểm thử.

**Kết quả sàng lọc.** Nhóm xếp một ảnh vào nhóm có tỷ lệ lỗi cao nếu mô hình dự đoán sai ít nhất 5% số điểm ảnh có nhãn. Bảng dưới đây cho biết các lỗi xuất hiện trong danh sách ưu tiên trước khi người đánh giá sửa mặt nạ.

| Chỉ số | Kết quả trên tập phát triển |
| --- | ---: |
| Số ảnh được chọn | 145 trên 690 (21,01%) |
| Tỷ lệ ảnh có nhiều lỗi được chọn trên tổng số ảnh có nhiều lỗi | 44,53% |
| Tỷ lệ kỳ vọng khi chọn ngẫu nhiên 145 ảnh | 21,01% |
| Tỷ lệ ảnh có nhiều lỗi nằm ngoài danh sách | 55,47% |
| Trong tất cả điểm ảnh bị gán nhầm thành đá lớn, tỷ lệ nằm trong danh sách ưu tiên | 80,92% |

Khi kiểm tra cùng số ảnh, quy tắc này giúp người đánh giá tiếp cận **gấp khoảng 2,12 lần số ảnh có nhiều lỗi** so với mức trung bình khi chọn ngẫu nhiên. Tuy vậy, hơn một nửa số ảnh có nhiều lỗi vẫn nằm ngoài danh sách. Vì thế, nhóm sẽ kiểm tra thêm một mẫu ảnh không bị gắn cờ và đo riêng số lỗi thực sự được sửa.

**Điều kiện nghiệm thu trên AWS.** Đối chiếu phiên bản ảnh với bản ghi tác vụ và nhật ký xử lý. Xác nhận chủ sở hữu có thể tải và kiểm tra đủ 13 tệp, xem lớp phủ ngay trong thẻ hiện tại, còn tài khoản khác không thể tải kết quả. Kiểm thử riêng việc lưu bản hiệu chỉnh. Ghi lại lỗi, thời gian chạy, chi phí và tài nguyên còn lại.

**Bàn giao.** Nhóm cung cấp ảnh mẫu, dự đoán có mã phiên bản, bản chỉnh sửa riêng và hướng dẫn chạy lại bản trình diễn tại máy cá nhân. Nếu được phép chạy trên AWS, nhóm đính kèm lịch sử tác vụ, nhật ký CloudWatch, thời gian chạy và biên bản dọn dẹp tài nguyên. Nếu chưa thể chạy thử, nhóm ghi rõ những mục còn thiếu.

#### Giá trị dài hạn

Việc giữ riêng dự đoán, bản hiệu chỉnh và nhãn tham chiếu cho phép nhóm đo mức cải thiện khi dành cùng thời lượng kiểm tra. Nhóm có thể thử ngưỡng khác hoặc thay mô hình mà vẫn giữ được lịch sử đánh giá. Nguyên mẫu phục vụ nghiên cứu ảnh xe tự hành, không dùng để điều khiển xe tự động.

**Nguồn:** [Dự án và kết quả đánh giá](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/README.md#research-results) · [Thông tin mô hình](https://github.com/LUONGDUCTHINH/marstriage-ai/blob/138f6c4eb5f924b21b18bf706b643e0023e37bc3/services/research_v1/inference/bundle/MODEL_CARD.md) · [NASA AI4MARS](https://data.nasa.gov/dataset/ai4mars-a-dataset-for-terrain-aware-autonomous-driving-on-mars).
