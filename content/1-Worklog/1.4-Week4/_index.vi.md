---
title: "Worklog Tuần 4"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Làm chủ kiến trúc bên trong Amazon S3 gồm các Storage Classes, tự động hóa vòng đời, Versioning, Replication, kiểm soát truy cập và mã hóa.
* So sánh ma trận lựa chọn dịch vụ lưu trữ AWS (EBS, EFS, FSx, S3) và tập trung hóa sao lưu với AWS Backup.
* Thiết kế phân phối nội dung tĩnh toàn cầu an toàn bằng Amazon CloudFront kết hợp Origin Access Control (OAC) và tối ưu cache.
* Hiểu sâu kiến trúc DNS trên Amazon Route 53, bản ghi Alias, Health Checks và các chính sách định tuyến lưu lượng.
* Thực hành triển khai website tĩnh trên S3 riêng tư sau CloudFront OAC, tạo Pre-signed URLs qua AWS CLI và mount Amazon EFS dùng chung giữa các EC2 đa AZ.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu các lớp lưu trữ Amazon S3, độ bền dữ liệu và quản lý vòng đời: <br>&emsp; + Độ bền 11 số 9 (`99.999999999%`) qua các lớp Standard, Standard-IA, One Zone-IA và Intelligent-Tiering <br>&emsp; + SLA truy xuất của Glacier Instant Retrieval, Glacier Flexible Retrieval và Glacier Deep Archive <br>&emsp; + S3 Versioning, Lifecycle Transition/Expiration và điều kiện tiên quyết của CRR/SRR Replication <br> - **Thực hành:** <br>&emsp; + Tạo S3 bucket bật Versioning, kích hoạt Block Public Access và mã hóa mặc định SSE-S3 <br>&emsp; + Cấu hình S3 Lifecycle chuyển object sang Standard-IA sau 30 ngày và Glacier sau 90 ngày <br>&emsp; + Upload nhiều phiên bản file để kiểm thử quy tắc xóa phiên bản cũ và khôi phục delete-marker | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu bảo mật Amazon S3, các chế độ mã hóa và chia sẻ tạm thời: <br>&emsp; + Bucket Policies so với IAM Policies và lý do tắt ACL (Bucket Owner Enforced) <br>&emsp; + Mã hóa phía máy chủ: SSE-S3 (AES-256), SSE-KMS (nhật ký kiểm toán & xoay khóa) và DSSE-KMS <br>&emsp; + Cấp quyền truy cập có thời hạn bằng S3 Pre-signed URLs kết hợp S3 VPC Gateway Endpoint <br> - **Thực hành:** <br>&emsp; + Viết Bucket Policy từ chối kết nối không dùng HTTPS (`aws:SecureTransport: false`) và yêu cầu header SSE-KMS <br>&emsp; + Tạo Pre-signed URL giới hạn thời gian bằng `aws s3 presign --expires-in 300` và kiểm tra mở trên trình duyệt <br>&emsp; + Xác nhận URL trực tiếp trả về `403 AccessDenied` trong khi Pre-signed URL tải xuống thành công | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu hệ thống tệp chia sẻ (EFS, FSx) và ma trận chọn dịch vụ lưu trữ: <br>&emsp; + So sánh EBS (block 1 AZ), EFS (NFSv4 đàn hồi đa AZ), FSx (Windows/Lustre/ONTAP/OpenZFS) và S3 (object) <br>&emsp; + Chế độ hiệu năng EFS (General Purpose / Max I/O) và Throughput (Elastic, Bursting, Provisioned) <br>&emsp; + Kế hoạch sao lưu tập trung AWS Backup, Vault Lock chống chỉnh sửa và sao chép liên Region <br> - **Thực hành:** <br>&emsp; + Khởi tạo Amazon EFS có mã hóa kèm Mount Targets tại 2 Private Subnets ở 2 AZ khác nhau <br>&emsp; + Cấu hình EFS Security Group chỉ mở cổng NFS (`2049`) từ Security Group của App EC2 <br>&emsp; + Mount EFS lên đồng thời 2 EC2 ở 2 AZ qua kết nối TLS (`mount -t efs -o tls`) và kiểm thử ghi đồng bộ | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu phân phối nội dung toàn cầu Amazon CloudFront và Origin Access Control: <br>&emsp; + Edge Locations, Regional Edge Caches, tỷ lệ Cache Hit Ratio và chính sách TTL <br>&emsp; + Bảo vệ S3 origin riêng tư bằng Origin Access Control (OAC) thay thế OAI cũ <br>&emsp; + Cơ chế Cache Invalidation so với đặt tên file theo phiên bản (`app.v2.js`) để tiết kiệm chi phí <br> - **Thực hành:** <br>&emsp; + Upload mã nguồn web tĩnh (`index.html`, CSS, JS) lên S3 bucket hoàn toàn riêng tư <br>&emsp; + Tạo CloudFront Distribution bật OAC, ép chuyển hướng HTTPS (`redirect-to-https`) và dùng policy `CachingOptimized` <br>&emsp; + Cập nhật S3 Bucket Policy theo CloudFront distribution ARN, kiểm chứng truy cập HTTPS toàn cầu và chạy invalidation | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu kiến trúc DNS Amazon Route 53 và các chính sách định tuyến lưu lượng: <br>&emsp; + Public Hosted Zones so với Private Hosted Zones (phân giải DNS nội bộ theo mô hình split-horizon) <br>&emsp; + Bản ghi Alias của Route 53 (hỗ trợ root domain, miễn phí truy vấn dịch vụ AWS) so với CNAME chuẩn <br>&emsp; + Routing Policies: Simple, Weighted, Latency, Failover (Active-Passive), Geolocation và Multi-Value Answer <br> - **Thực hành:** <br>&emsp; + Phân tích luồng phân giải DNS và cấu hình Alias trỏ tới CloudFront Distribution và ALB <br>&emsp; + Thiết kế sơ đồ định tuyến Failover Active-Passive kết hợp Route 53 Health Checks và trang dự phòng S3 <br>&emsp; + Thu hồi EFS Mount Targets, CloudFront Distribution và các phiên bản object S3 sau khi ghi chép kết quả | 23/10/2026 | 23/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 4:

* **Kiến trúc & Bảo mật Amazon S3:**
  * Thành thạo phân tầng lưu trữ S3 và tự động hóa vòng đời dữ liệu:
    * Phân biệt toàn bộ 7 lớp lưu trữ S3 dựa theo tần suất truy cập, thời gian lưu trữ tối thiểu (`30`, `90` và `180` ngày) và độ trễ khôi phục (từ mili-giây đến `12` giờ)
    * Bật S3 Versioning và viết Lifecycle Policies tự động chuyển dữ liệu nguội sang Standard-IA (30 ngày) rồi Glacier Flexible Retrieval (90 ngày), đồng thời dọn dẹp phiên bản cũ
    * Nắm rõ điều kiện bắt buộc Versioning ở cả bucket nguồn và đích khi thiết lập Cross-Region Replication (CRR) và Same-Region Replication (SRR)
    * Khai thác tính nhất quán mạnh mẽ Read-After-Write trên S3 đảm bảo thấy ngay dữ liệu vừa `PUT`/`DELETE`
  * Áp dụng kiểm soát bảo mật đa lớp cho Amazon S3:
    * Duy trì S3 Block Public Access ở mức cao nhất (`BlockPublicAcls`, `IgnorePublicAcls`, `BlockPublicPolicy`, `RestrictPublicBuckets`) kèm tắt ACL (Bucket Owner Enforced)
    * Cấu hình Bucket Policy chặn kết nối không mã hóa (`aws:SecureTransport: false`) và đối chiếu SSE-S3, SSE-KMS (ghi vết CloudTrail) với DSSE-KMS
    * Tạo Pre-signed URLs giới hạn 5 phút qua `aws s3 presign s3://<bucket>/<key> --expires-in 300`, đồng thời kiểm chứng URL gốc trực tiếp trả về `403 AccessDenied`

* **Ma trận Lưu trữ AWS & Hệ thống Tệp Dùng chung (EBS, EFS, FSx):**
  * Hình thành tiêu chuẩn lựa chọn dịch vụ lưu trữ phù hợp từng bài toán:
    * Chọn EBS cho block volume độ trễ thấp trong 1 AZ, EFS cho hệ thống tệp POSIX NFSv4 chia sẻ đa AZ trên Linux, FSx (`Windows File Server`, `Lustre`, `NetApp ONTAP`, `OpenZFS`) cho giao thức tệp doanh nghiệp/HPC chuyên biệt và S3 cho kho đối tượng không giới hạn
    * Phân biệt các chế độ EFS Performance Modes (`General Purpose` so với `Max I/O`) và Throughput Modes (`Elastic`, `Bursting`, `Provisioned`)
  * Triển khai và kiểm chứng thực tế Amazon EFS đa AZ:
    * Khởi tạo EFS có mã hóa với chế độ Elastic Throughput và đặt Mount Targets tại 2 Private Subnets (cổng `2049` chỉ mở cho `sg-app`)
    * Mount thành công ổ đĩa dùng chung qua TLS (`mount -t efs -o tls`) đồng thời trên hai EC2 ở AZ-a và AZ-b, ghi nhận đồng bộ tệp tức thì giữa hai máy chủ

* **Phân phối Nội dung Toàn cầu với CloudFront & OAC:**
  * Xây dựng luồng phân phối tài nguyên tĩnh qua mạng biên mà không công khai S3 bucket:
    * Triển khai CloudFront Distribution phục vụ dữ liệu từ S3 riêng tư qua Origin Access Control (OAC) ký xác thực SigV4 với principal `cloudfront.amazonaws.com`
    * Bật `Redirect HTTP to HTTPS`, hỗ trợ HTTP/2 + HTTP/3 và gắn Cache Policy `CachingOptimized` nhằm tối đa hóa Cache Hit Ratio tại Edge
    * Thực hành xóa cache có chọn lọc (`/index.html`) và áp dụng kỹ thuật gắn hash vào tên file tĩnh (`bundle.<hash>.js`) để tránh tốn chi phí invalidation lặp lại

* **Kỹ thuật DNS & Sao lưu Tập trung (Route 53 & AWS Backup):**
  * Thiết kế hệ thống phân giải tên miền và định tuyến chịu lỗi toàn cầu với Route 53:
    * Phân tách Public Hosted Zones và Private Hosted Zones gắn với VPC nội bộ (`enableDnsHostnames` + `enableDnsSupport`)
    * Sử dụng bản ghi Route 53 Alias ngay tại apex domain (`example.com`) trỏ thẳng tới CloudFront và ALB với chi phí truy vấn Alias về dịch vụ AWS bằng 0
    * Áp dụng các Routing Policies theo kịch bản: Simple, Weighted (triển khai canary), Latency (chọn Region trễ thấp nhất), Failover (Active-Passive kết hợp Health Checks), Geolocation (tuân thủ vùng địa lý) và Multi-Value Answer
  * Chuẩn hóa quản trị sao lưu đa dịch vụ qua AWS Backup:
    * Thiết lập AWS Backup Plans với lịch chạy cron tự động, vòng đời lưu trữ, quy tắc sao chép liên Region và khóa chống sửa xóa Vault Lock WORM

* **Điểm chính rút ra:**
  * Nắm vững cách thiết kế pipeline lưu trữ và phân phối toàn cầu vừa tiết kiệm chi phí vừa bảo mật tuyệt đối với S3, EFS, CloudFront OAC và Route 53
  * Loại bỏ hoàn toàn rủi ro lộ dữ liệu công khai trên S3 nhờ Block Public Access, Bucket Policy ép HTTPS, Pre-signed URLs và CloudFront OAC
  * Hiểu cách EFS giải quyết bài toán chia sẻ tệp đồng thời giữa nhiều máy chủ ở các AZ khác nhau khi mở rộng quy mô ngang
  * Hoàn thiện nền tảng lưu trữ và phân phối biên để kết hợp cùng Elastic Load Balancing và Auto Scaling Groups trong tuần 5
