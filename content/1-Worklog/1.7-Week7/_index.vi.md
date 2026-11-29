---
title: "Worklog Tuần 7"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Làm chủ cơ chế thực thi bên trong AWS Lambda, tỷ lệ mở rộng vCPU theo RAM, kiểm soát đồng thời (concurrency), giảm cold start và các mô hình kích hoạt.
* Thiết kế giao diện HTTP phi máy chủ với Amazon API Gateway, so sánh REST API và HTTP API, cơ chế xác thực, throttling và CORS.
* Kiến trúc hóa hệ thống truyền thông điệp tách rời và điều phối quy trình bằng Amazon SQS, Amazon SNS, Amazon EventBridge và AWS Step Functions.
* Triển khai xử lý lỗi bất đồng bộ bền vững với Dead-Letter Queues (DLQ), Lambda Destinations, Visibility Timeout và khóa idempotency.
* Xây dựng hoàn chỉnh Serverless CRUD REST API (API Gateway + Lambda + DynamoDB), bộ xử lý sự kiện upload S3 và pipeline cảnh báo SQS + Lambda + DLQ + SNS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc bên trong AWS Lambda, vòng đời thực thi và kiểm soát tải: <br>&emsp; + Cấp phát bộ nhớ (`128 MB` đến `10.240 MB`) kéo theo tăng vCPU tỷ lệ thuận (`1.769 MB` = 1 vCPU) và giới hạn timeout `900s` <br>&emsp; + Execution Roles (Least Privilege), biến môi trường, Lambda Layers và tối ưu Cold Start <br>&emsp; + So sánh Unreserved Concurrency, Reserved Concurrency (chống quá tải) và Provisioned Concurrency <br> - **Thực hành:** <br>&emsp; + Viết các hàm Lambda (Python/Node.js) kèm IAM Execution Role giới hạn đúng bảng DynamoDB và Log Group <br>&emsp; + Đóng gói thư viện dùng chung vào Lambda Layer và gắn cho nhiều hàm Lambda <br>&emsp; + Gọi đồng bộ bằng `aws lambda invoke` và đo thời gian thực thi giữa cấu hình `128 MB` và `512 MB` | 09/11/2026 | 09/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu kiến trúc Amazon API Gateway và thiết kế Serverless REST API: <br>&emsp; + HTTP API (độ trễ và chi phí thấp, JWT/IAM) so với REST API (API Keys, Usage Plans, cache, WAF, ánh xạ request) <br>&emsp; + Lambda Proxy Integration (`event.requestContext`, tham số path/query và cấu trúc phản hồi JSON) <br>&emsp; + Triển khai Stage, Throttling (Rate & Burst limits), CORS preflight và Cognito/Lambda Authorizers <br> - **Thực hành:** <br>&emsp; + Xây dựng Serverless CRUD REST API (`POST /items`, `GET /items/{id}`, `DELETE /items/{id}`) kết nối Lambda và DynamoDB <br>&emsp; + Bật header CORS và cấu hình giới hạn tốc độ trên stage (`rateLimit: 50`, `burstLimit: 100`) <br>&emsp; + Kiểm thử toàn bộ các endpoint CRUD qua `curl` và xác nhận dữ liệu ghi vào DynamoDB cùng log trên CloudWatch | 10/11/2026 | 10/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu S3 Event Notifications và mô hình kích hoạt Lambda bất đồng bộ: <br>&emsp; + So sánh Synchronous (API Gateway), Asynchronous (S3, SNS — hàng đợi nội bộ và tự thử lại 2 lần) và Event Source Mapping (SQS, DynamoDB Streams) <br>&emsp; + Bộ lọc tiền tố/hậu tố cho S3 Event Notifications (`s3:ObjectCreated:*`) và Resource-based Policy <br>&emsp; + Xử lý lỗi bất đồng bộ bằng Lambda On-Failure Destinations so với Dead-Letter Queues <br> - **Thực hành:** <br>&emsp; + Cấu hình S3 Event Notification lọc tiền tố `uploads/` kích hoạt Lambda xử lý metadata tệp <br>&emsp; + Viết code Lambda bóc tách sự kiện S3 (key, dung lượng, ETag, thời gian) lưu vào bảng DynamoDB <br>&emsp; + Upload tệp thử nghiệm qua AWS CLI và kiểm tra bản ghi metadata được lập chỉ mục tức thì trong DynamoDB | 11/11/2026 | 11/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu hàng đợi tách rời Amazon SQS & SNS và khả năng chống nghẽn: <br>&emsp; + SQS Standard (thông lượng cao, at-least-once) so với FIFO (`MessageGroupId`, `MessageDeduplicationId`, exactly-once) <br>&emsp; + SQS Visibility Timeout (đặt >= 6x Lambda timeout), Long Polling (`WaitTimeSeconds: 20`) và DLQ Redrive Policy (`maxReceiveCount: 3`) <br>&emsp; + Mẫu Pub/Sub Fan-out của SNS đẩy một sự kiện tới đồng thời nhiều SQS queues và email/HTTPS <br> - **Thực hành:** <br>&emsp; + Tạo hàng đợi SQS chính kết nối với SQS Dead-Letter Queue (`maxReceiveCount: 3`) và một SNS Alert Topic <br>&emsp; + Gắn Lambda worker qua SQS Event Source Mapping (`BatchSize: 5`, bật `ReportBatchItemFailures`) <br>&emsp; + Đẩy thông điệp lỗi giả lập, quan sát 3 lần thử lại đưa vào DLQ và kích hoạt CloudWatch Alarm gửi cảnh báo qua SNS | 12/11/2026 | 12/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu Amazon EventBridge và điều phối quy trình AWS Step Functions: <br>&emsp; + EventBridge Default/Custom Event Buses, lọc mẫu JSON, tích hợp SaaS và Archive/Replay sự kiện <br>&emsp; + AWS Step Functions Standard (lưu vết kiểm toán tối đa 1 năm) so với Express (tải sự kiện lớn ngắn hạn) <br>&emsp; + Điều phối giao dịch đa bước bằng các trạng thái `Task`, `Choice`, `Parallel`, `Retry` và `Catch` trong ASL <br> - **Thực hành:** <br>&emsp; + Tạo EventBridge Rule bắt sự kiện tùy chỉnh (`OrderPlaced`) định tuyến song song tới SQS và CloudWatch Logs <br>&emsp; + Thiết kế định nghĩa ASL Step Functions điều phối kiểm tra đơn hàng, thử lại thanh toán và hoàn tác khi lỗi <br>&emsp; + Xóa các API Gateway stage, Lambda functions, SQS queues và bảng DynamoDB sau khi lưu tài liệu thực hành | 13/11/2026 | 13/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 7:

* **Compute & Kiểm soát Đồng thời trên AWS Lambda:**
  * Nắm vững mô hình thực thi Lambda, tinh chỉnh hiệu năng và rào chắn vận hành:
    * Chọn cấu hình RAM (`128 MB`–`10.240 MB`) hiểu rõ CPU, băng thông mạng và lưu trữ `/tmp` tăng tỷ lệ thuận (`1.769 MB` = 1 vCPU), đồng thời giữ timeout dưới giới hạn `900s`
    * Tách thư viện dùng chung vào Lambda Layers tái sử dụng và gắn IAM Execution Roles theo Least Privilege chỉ cho phép truy cập đúng bảng DynamoDB và CloudWatch Log Group
    * Phân biệt Unreserved Concurrency, Reserved Concurrency (bảo vệ CSDL RDS/API phía sau không bị quá tải) và Provisioned Concurrency (triệt tiêu cold start cho API nhạy độ trễ)
  * Triển khai thuần thục cả 3 cơ chế gọi hàm Lambda:
    * Thực hành Synchronous (API Gateway), Asynchronous (S3 notification qua hàng đợi nội bộ, tự thử lại 2 lần kèm On-Failure Destinations) và Event Source Mapping (SQS kèm báo lỗi từng phần tử trong batch)
    * Đo kiểm độ chênh lệch thời gian thực thi giữa mức bộ nhớ `128 MB` và `512 MB` bằng `aws lambda invoke`

* **Serverless APIs với Amazon API Gateway:**
  * Thiết kế và phát hành REST endpoints phi máy chủ không cần quản trị server:
    * Đối chiếu API Gateway HTTP API (chi phí thấp hơn tới 70% và độ trễ tối thiểu cho JWT/IAM + Lambda) với REST API (hỗ trợ API Keys, Usage Plans, cache phản hồi, gắn WAF và ánh xạ dữ liệu)
    * Xây dựng Serverless CRUD API (`POST`, `GET`, `DELETE` trên `/items`) dùng Lambda Proxy Integration kết nối DynamoDB
    * Cấu hình giới hạn lưu lượng stage (`rateLimit: 50`, `burstLimit: 100`), header CORS preflight, mô hình Cognito/Lambda Authorizer và mã phản hồi HTTP chuẩn hóa (`200`, `201`, `400`, `404`, `500`)

* **Truyền thông điệp Hướng Sự kiện & Fan-Out (SQS, SNS, EventBridge):**
  * Xây dựng pipeline bất đồng bộ tách rời, chịu tải đột biến và cô lập thông điệp lỗi:
    * Phân biệt SQS Standard (thông lượng gần như vô hạn, at-least-once) với SQS FIFO (đảm bảo thứ tự qua `MessageGroupId` và chống trùng lặp 5 phút qua `MessageDeduplicationId`)
    * Bật Long Polling (`WaitTimeSeconds=20`) giảm truy vấn rỗng, đặt Visibility Timeout >= 6 lần Lambda timeout và bật `ReportBatchItemFailures` tránh xử lý lại các message đã thành công
    * Triển khai luồng S3 `uploads/` Event Notification tự động ghi metadata vào DynamoDB và pipeline SQS + Lambda + DLQ (`maxReceiveCount=3`) + CloudWatch Alarm + SNS email cảnh báo
  * Chuẩn hóa định tuyến sự kiện trung tâm bằng Amazon EventBridge:
    * Thiết lập EventBridge Rules lọc thuộc tính JSON để phân phối sự kiện tới nhiều consumer độc lập và nắm rõ tính năng Archive/Replay sự kiện

* **Mẫu Thiết kế Chịu lỗi Bất đồng bộ & Cô lập Lỗi:**
  * Xây dựng cơ chế cách ly thông điệp độc hại (poison message) và thử lại từng phần tử trong batch:
    * Đặt SQS `VisibilityTimeout` >= 6 lần Lambda timeout cộng thời gian cửa sổ batch để tránh hai worker xử lý trùng một thông điệp
    * Bật `ReportBatchItemFailures` (`BatchSize=5`) để chỉ giữ lại `itemIdentifier` bị lỗi thay vì đưa cả batch quay lại hàng đợi
    * Kết nối SQS Dead-Letter Queue (`maxReceiveCount=3`) với CloudWatch Alarm (`ApproximateNumberOfMessagesVisible`) gửi cảnh báo tức thì qua SNS email
    * Đảm bảo tính idempotent phía consumer bằng `ConditionExpression` (`attribute_not_exists(eventId)`) trên DynamoDB trước cơ chế at-least-once

* **Điều phối Quy trình với AWS Step Functions:**
  * Tách biệt logic điều phối đa bước ra khỏi mã nguồn Lambda đơn khối:
    * So sánh Standard Workflows (lịch sử kiểm toán chính xác một lần, chạy tới 1 năm) và Express Workflows (xử lý lưu lượng sự kiện cực lớn dưới 5 phút)
    * Thiết kế state machine bằng Amazon States Language (ASL) kết hợp `Task`, `Choice`, `Parallel`, `Retry` exponential backoff và nhánh `Catch` xử lý bù trừ (saga compensation)

* **Điểm chính rút ra:**
  * Chuyển dịch từ mô hình máy chủ EC2 chạy liên tục sang kiến trúc Serverless trả tiền theo lần gọi, tự co giãn và có cơ chế thử lại tích hợp sẵn
  * Hiểu rõ cách đệm hàng đợi SQS, Dead-Letter Queues và EventBridge bảo vệ hệ thống backend trước đột biến tải và lỗi dây chuyền
  * Nhận diện các giới hạn của Lambda (trần thực thi 15 phút, kích thước gói, cold start) — nơi container mang lại tính linh hoạt và kiểm soát cao hơn
  * Chuẩn bị kinh nghiệm đóng gói API và dịch vụ backend để triển khai lên Docker, Amazon ECR, ECS Fargate và tìm hiểu EKS trong tuần 8
