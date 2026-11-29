---
title: "Worklog Tuần 9"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Triển khai khả năng quan sát toàn diện bằng Amazon CloudWatch Metrics, Log Groups, Logs Insights, Composite Alarms, Dashboards và CloudWatch Agent.
* Thiết lập hệ thống kiểm toán và tuân thủ cấu hình với AWS CloudTrail (Management & Data Events) kết hợp AWS Config rules.
* Làm chủ bảo vệ dữ liệu mật mã học bằng AWS KMS Customer Managed Keys (CMKs), Envelope Encryption, Key Policies và xoay khóa tự động.
* Loại bỏ bí mật mã hóa cứng trong mã nguồn bằng cách đối chiếu và áp dụng AWS Secrets Manager với AWS Systems Manager Parameter Store.
* Gia cố vành đai bảo mật bằng AWS Certificate Manager (ACM), AWS WAF (Managed Rules & Rate Limiting), AWS Shield, Amazon GuardDuty và Security Hub.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon CloudWatch metrics, phân tích log và cảnh báo chủ động: <br>&emsp; + Metrics mặc định của AWS so với Custom Metrics và CloudWatch Agent (thu thập RAM & Disk trên EC2) <br>&emsp; + CloudWatch Log Groups, chính sách giữ log (tránh phình chi phí lưu trữ) và cú pháp Logs Insights <br>&emsp; + Metric Alarms, Composite Alarms (gộp điều kiện AND/OR giảm nhiễu) và Dashboards vận hành <br> - **Thực hành:** <br>&emsp; + Xây dựng CloudWatch Dashboard tổng hợp lỗi ALB `5xx`, TargetResponseTime và hiệu năng CPU <br>&emsp; + Cấu hình Metric Alarms (`HTTPCode_ELB_5XX_Count >= 5` và `CPUUtilization >= 80%`) đẩy thông báo về SNS <br>&emsp; + Viết truy vấn CloudWatch Logs Insights thống kê endpoint lỗi nhiều nhất và độ trễ p95 | 23/11/2026 | 23/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu kiểm toán AWS CloudTrail và theo dõi tuân thủ AWS Config: <br>&emsp; + CloudTrail Management Events (gọi API control plane) so với Data Events (truy xuất S3 object/gọi Lambda) <br>&emsp; + Multi-Region Trail bật Log File Integrity Validation (`SHA-256`) lưu vào S3 bucket chống sửa xóa <br>&emsp; + Lịch sử thay đổi cấu hình AWS Config và Managed Rules (phát hiện EBS chưa mã hóa hoặc S3 công khai) <br> - **Thực hành:** <br>&emsp; + Tra cứu các lệnh gọi API IAM, EC2 và S3 gần nhất trong CloudTrail Event History (`EventName`, `SourceIP`, `UserIdentity`) <br>&emsp; + Tạo Multi-Region CloudTrail ghi log về S3 bucket riêng có mã hóa và bật Log File Validation <br>&emsp; + Kiểm tra đánh giá tuân thủ của các AWS Config Rules (`s3-bucket-public-read-prohibited`, `encrypted-volumes`) | 24/11/2026 | 24/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu mật mã AWS KMS, Envelope Encryption và Key Policies: <br>&emsp; + Phân biệt AWS Owned, AWS Managed (`aws/s3`) và Customer Managed Keys (CMK) cùng chia sẻ liên tài khoản <br>&emsp; + Luồng Envelope Encryption (`GenerateDataKey` sinh khóa DEK bản rõ và bản mã hóa) <br>&emsp; + Tách biệt quyền Key Administrator với Key User trong Key Policy và bật Automatic Annual Key Rotation <br> - **Thực hành:** <br>&emsp; + Tạo Symmetric Customer Managed Key (`alias/fcaj-data-kms`) và kích hoạt xoay khóa tự động hằng năm <br>&emsp; + Viết Key Policy tách biệt Key Admin (chỉ quản trị khóa) và Role ứng dụng (chỉ được `kms:Decrypt`, `kms:GenerateDataKey`) <br>&emsp; + Bật mã hóa mặc định SSE-KMS trên S3 bucket lab và kiểm tra metadata khóa bằng `aws s3api head-object` | 25/11/2026 | 25/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu quản lý bí mật: AWS Secrets Manager so với SSM Parameter Store: <br>&emsp; + AWS Secrets Manager tự động xoay mật khẩu qua Lambda, tích hợp gốc với RDS và chi phí theo từng secret <br>&emsp; + SSM Parameter Store Standard (`4 KB`, miễn phí) so với Advanced (`8 KB`, TTL policy) dùng `SecureString` KMS <br>&emsp; + Kỹ thuật cache secret trong bộ nhớ runtime của Lambda/ECS để giảm độ trễ và chi phí gọi API <br> - **Thực hành:** <br>&emsp; + Lưu host, port, username và password CSDL dạng JSON secret trong AWS Secrets Manager mã hóa bằng CMK <br>&emsp; + Lưu biến cấu hình thường vào SSM Parameter Store và khóa API nhạy cảm ở dạng `SecureString` <br>&emsp; + Đọc secret bằng code Python/Lambda thông qua IAM Role (`secretsmanager:GetSecretValue`) | 26/11/2026 | 26/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu phòng thủ vành đai: ACM, AWS WAF, Shield, GuardDuty và Security Hub: <br>&emsp; + AWS Certificate Manager (ACM) cấp chứng chỉ TLS xác thực DNS và gia hạn tự động cho CloudFront/ALB <br>&emsp; + AWS WAF Web ACLs: `AWSManagedRulesCommonRuleSet` (OWASP Top 10), chặn SQLi/XSS, Geo-blocking và Rate Limiting <br>&emsp; + AWS Shield Standard (chống DDoS Layer 3/4 miễn phí) so với Shield Advanced, Amazon GuardDuty và Security Hub <br> - **Thực hành:** <br>&emsp; + Tạo AWS WAFv2 Web ACL kết hợp `AWSManagedRulesCommonRuleSet` và Rate-Based Rule (`100` request/5 phút mỗi IP) <br>&emsp; + Gắn Web ACL vào ALB hoặc CloudFront và kiểm chứng phản hồi chặn (`403 Forbidden`) khi gửi burst/SQLi mẫu <br>&emsp; + Dọn dẹp log CloudTrail S3, WAF Web ACL, đặt lịch xóa Secrets Manager và Customer Managed KMS Key | 27/11/2026 | 27/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 9:

* **Khả năng Quan sát với Amazon CloudWatch:**
  * Xây dựng hệ thống theo dõi chỉ số và phân tích log tập trung cho cả hạ tầng lẫn ứng dụng:
    * Thiết lập Unified CloudWatch Dashboards giám sát lưu lượng ALB `5xx`/`4xx`, thời gian phản hồi và mức sử dụng tài nguyên compute
    * Áp dụng chính sách giữ log (`14–30` ngày cho môi trường thử nghiệm) thay vì lưu vô thời hạn để tối ưu chi phí CloudWatch Logs
    * Viết truy vấn CloudWatch Logs Insights (`fields`, `filter`, `stats count() by path`, `sort`) trên log JSON để tính độ trễ p95 và lọc endpoint lỗi nhiều nhất
    * Cấu hình Metric Alarms (`HTTPCode_ELB_5XX_Count >= 5`, `CPUUtilization >= 80%`) và Composite Alarms giảm nhiễu gửi cảnh báo qua SNS
  * Quy hoạch giám sát sâu bên trong hệ điều hành ngoài lớp hypervisor:
    * Nắm rõ quy trình triển khai Unified CloudWatch Agent để thu thập chỉ số RAM (`mem_used_percent`) và Disk (`disk_used_percent`) không có sẵn mặc định trên EC2

* **Kiểm toán & Tuân thủ (CloudTrail & AWS Config):**
  * Thiết lập nhật ký truy vết bất biến và đánh giá cấu hình liên tục:
    * Phân biệt CloudTrail Management Events (hoạt động API quản trị: `EventName`, `SourceIPAddress`, `UserIdentity`) với Data Events tần suất lớn (`s3:GetObject`, `lambda:InvokeFunction`)
    * Triển khai Multi-Region CloudTrail ghi log mã hóa về S3 bật SHA-256 Log File Integrity Validation giúp phát hiện mọi chỉnh sửa trái phép sau khi ghi log
    * Khai thác lịch sử cấu hình AWS Config và Managed Rules (`s3-bucket-public-read-prohibited`, `encrypted-volumes`) tự động phát hiện sai lệch chuẩn bảo mật

* **Mã hóa KMS & Quản lý Bí mật (Secrets Manager, Parameter Store):**
  * Áp dụng Envelope Encryption và phân quyền quản trị khóa chặt chẽ:
    * Phân biệt AWS Owned, AWS Managed (`aws/s3`) và Customer Managed Keys (CMK) về quyền kiểm soát xoay khóa và chia sẻ liên tài khoản
    * Nắm vững cơ chế KMS Envelope Encryption (`kms:GenerateDataKey` sinh khóa DEK bản rõ để mã hóa dữ liệu cục bộ nhanh và bản mã lưu kèm dữ liệu)
    * Tạo Symmetric Customer Managed Key (`alias/fcaj-data-kms`) bật xoay khóa tự động hằng năm và tách bạch Key Administrators khỏi Key Users trong Key Policy
    * Cấu hình S3 SSE-KMS và kiểm chứng KMS Key ARN trong metadata đối tượng bằng lệnh `aws s3api head-object`
  * Loại bỏ hoàn toàn thông tin đăng nhập dạng văn bản thuần khỏi mã nguồn và tệp cấu hình:
    * Đối chiếu AWS Secrets Manager (xoay khóa tự động bằng Lambda, tích hợp sẵn RDS, phí `$0.40/secret/tháng`) với SSM Parameter Store (Standard `4 KB` miễn phí so với Advanced `8 KB` + `SecureString` mã hóa KMS)
    * Truy xuất cấu hình kết nối CSDL JSON qua IAM Role (`secretsmanager:GetSecretValue`) kèm cache bộ nhớ runtime và tuân thủ cửa sổ phục hồi 7–30 ngày khi thu hồi

* **Phòng thủ Vành đai & Phát hiện Đe dọa (ACM, WAF, Shield, GuardDuty, Security Hub):**
  * Gia cố lớp biên ứng dụng trước các cuộc tấn công DDoS và tầng Layer 7:
    * Hiểu cơ chế xác thực DNS (`CNAME` trên Route 53) của ACM để cấp và gia hạn tự động chứng chỉ TLS miễn phí cho CloudFront (`us-east-1`) và ALB theo Region
    * Xây dựng và kiểm thử AWS WAFv2 Web ACL kết hợp `AWSManagedRulesCommonRuleSet` (OWASP Top 10), quy tắc chặn SQLi/XSS cùng Rate-Based Rule (`100` request/5 phút/IP) trả về `403 Forbidden` khi vượt ngưỡng
    * Hệ thống hóa tầng phát hiện mối đe dọa: AWS Shield Standard (bảo vệ DDoS Layer 3/4 mặc định) so với Shield Advanced, Amazon GuardDuty (phát hiện bất thường bằng ML trên CloudTrail, DNS, VPC Flow Logs) và Security Hub (tổng hợp chuẩn CIS/AWS Best Practices)
  * Thực thi kỷ luật thu hồi tài nguyên bảo mật sau thử nghiệm:
    * Đặt lịch xóa KMS CMK (chờ tối thiểu 7 ngày), xóa test secret trên Secrets Manager và dọn sạch kho log CloudTrail tạm thời trên S3

* **Điểm chính rút ra:**
  * Hoàn thiện bốn trụ cột vận hành an toàn: quan sát tập trung (CloudWatch), kiểm toán truy vết (CloudTrail/Config), bảo vệ bí mật/mã hóa (KMS/Secrets Manager) và tường lửa ứng dụng (WAF/ACM)
  * Nắm rõ quy trình truy vết ai đã gọi API, cách xoay khóa bí mật an toàn và cách chặn lưu lượng HTTP độc hại ngay tại lớp biên
  * Tuân thủ quy trình thu hồi an toàn đối với KMS CMK (chờ tối thiểu 7 ngày xóa) và cửa sổ khôi phục của Secrets Manager
  * Chuẩn bị đầy đủ chuẩn bảo mật và giám sát để đóng gói thành mã nguồn tự động bằng Infrastructure as Code và CI/CD ở tuần 10
