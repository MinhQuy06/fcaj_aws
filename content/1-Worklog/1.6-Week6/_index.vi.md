---
title: "Worklog Tuần 6"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Áp dụng tiêu chí chọn cơ sở dữ liệu chuyên biệt (purpose-built) cho tải quan hệ (RDS/Aurora), NoSQL (DynamoDB) và bộ nhớ đệm (ElastiCache).
* Hiểu rõ cơ chế High Availability trên Amazon RDS (Multi-AZ đồng bộ) so với Read Replicas (nhân bản bất đồng bộ mở rộng đọc), sao lưu và Point-in-Time Recovery (PITR).
* Nắm vững kiến trúc lưu trữ phân tán của Amazon Aurora, Aurora Serverless v2 và Global Database.
* Thiết kế bảng Amazon DynamoDB với Partition Key, Sort Key, LSI/GSI, các chế độ dung lượng, Streams, TTL và DAX.
* Triển khai thực tế Amazon RDS trong subnet cô lập và bảng DynamoDB kèm Global Secondary Index, kiểm chứng kết nối từ tầng App, sao lưu và thao tác CRUD qua AWS CLI.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu hệ sinh thái cơ sở dữ liệu AWS và nền tảng Amazon RDS: <br>&emsp; + So sánh đảm bảo ACID của CSDL quan hệ, khả năng mở rộng ngang NoSQL và cache dưới mili-giây <br>&emsp; + Các engine RDS (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server) và DB Subnet Groups <br>&emsp; + Multi-AZ synchronous standby (tự động failover DNS) so với Read Replicas (mở rộng đọc bất đồng bộ) <br> - **Thực hành:** <br>&emsp; + Tạo RDS DB Subnet Group trải trên 2 Isolated DB Subnets (`10.0.21.0/24`, `10.0.22.0/24`) <br>&emsp; + Cấu hình `sg-db` chỉ cho phép cổng `5432`/`3306` từ `sg-app` và tắt truy cập công cộng (`--no-publicly-accessible`) <br>&emsp; + Khởi tạo RDS PostgreSQL/MySQL mã hóa bằng KMS và kiểm tra cấu hình Automated Backups | 02/11/2026 | 02/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu vận hành bền vững RDS, Parameter Groups và kiến trúc Amazon Aurora: <br>&emsp; + Automated Backups (1–35 ngày) + Point-in-Time Recovery (PITR) theo từng giây so với Manual Snapshots <br>&emsp; + Custom DB Parameter Groups, gộp kết nối với RDS Proxy và xác thực IAM Database Auth <br>&emsp; + Lưu trữ 6 bản sao trên 3 AZ của Amazon Aurora (tối đa 128 TiB), Aurora Serverless v2 (ACUs) và Global Database <br> - **Thực hành:** <br>&emsp; + Kết nối từ Private App EC2 qua SSM Session Manager vào endpoint RDS cô lập để tạo schema và bảng thử nghiệm <br>&emsp; + Tạo Manual DB Snapshot, thêm/xóa dữ liệu mẫu và thực hành quy trình khôi phục từ Snapshot/PITR <br>&emsp; + Đối chiếu cơ chế failover của RDS Multi-AZ với cơ chế reader/writer endpoints trên cụm Aurora | 03/11/2026 | 03/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu thiết kế mô hình dữ liệu và hiệu năng Amazon DynamoDB: <br>&emsp; + Khóa chính: Simple (Partition Key) so với Composite (Partition Key + Sort Key) và tránh hot-partition <br>&emsp; + Local Secondary Indexes (LSI, giới hạn 10 GB, chỉ tạo lúc lập bảng) so với Global Secondary Indexes (GSI, tạo linh hoạt) <br>&emsp; + So sánh chế độ On-Demand (`PAY_PER_REQUEST`) và Provisioned (`RCU`/`WCU` kèm Auto Scaling) <br> - **Thực hành:** <br>&emsp; + Tạo bảng DynamoDB (`fcaj-orders`) với khóa tổ hợp (`CustomerId` HASH, `OrderDate` RANGE) <br>&emsp; + Thêm Global Secondary Index (`StatusIndex`) theo `OrderStatus` và `TotalAmount` <br>&emsp; + Nạp dữ liệu mẫu bằng `aws dynamodb put-item` và truy vấn có điều kiện qua `aws dynamodb query` | 04/11/2026 | 04/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu tính năng nâng cao của DynamoDB và kiến trúc Amazon ElastiCache: <br>&emsp; + DynamoDB Streams (CDC hướng sự kiện), Time to Live (TTL tự xóa không tốn WCU) và bộ nhớ đệm DAX <br>&emsp; + So sánh ElastiCache Redis/Valkey (persistence, replication, sorted sets, Pub/Sub) với Memcached <br>&emsp; + Các mẫu thiết kế cache: Cache-Aside (lazy loading), Write-Through và chống thundering herd bằng TTL jitter <br> - **Thực hành:** <br>&emsp; + Bật thuộc tính Time to Live (`expiresAt`) và DynamoDB Streams (`NEW_AND_OLD_IMAGES`) trên bảng lab <br>&emsp; + Thực thi ghi có điều kiện `UpdateItem` (`ConditionExpression`) và so sánh mức tiêu thụ RCU giữa `Scan` và `Query` <br>&emsp; + Thiết kế luồng Cache-Aside với ElastiCache Redis/Valkey cho lưu trữ session và cache danh mục đọc nhiều | 05/11/2026 | 05/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu bảo mật CSDL, mở rộng kết nối và kỷ luật thu hồi tài nguyên lab: <br>&emsp; + Lưu trữ thông tin đăng nhập CSDL trong AWS Secrets Manager thay cho file cấu hình cứng <br>&emsp; + Giải quyết bài toán tràn kết nối từ Lambda/microservices bằng RDS Proxy <br>&emsp; + Quản trị chi phí cho RDS Multi-AZ, provisioned IOPS và các Snapshot tồn đọng <br> - **Thực hành:** <br>&emsp; + Kiểm chứng tính cô lập của DB Subnet Group bằng VPC Reachability Analyzer (xác nhận không có đường tới IGW) <br>&emsp; + Tổng hợp số liệu truy vấn DynamoDB và chẩn đoán kết nối RDS vào tài liệu thực tập <br>&emsp; + Xóa RDS lab (dọn sạch snapshot phát sinh), xóa bảng DynamoDB và các EBS volume không còn dùng | 06/11/2026 | 06/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 6:

* **Chiến lược Lựa chọn Cơ sở dữ liệu Chuyên biệt:**
  * Thiết lập tiêu chí chọn đúng hệ quản trị dữ liệu cho từng loại workload trên AWS:
    * Chọn Amazon RDS/Aurora khi cần tính toàn vẹn giao dịch ACID, câu lệnh join phức tạp và lược đồ quan hệ chặt chẽ
    * Chọn Amazon DynamoDB cho nhu cầu truy xuất key-value/document ở độ trễ dưới 10 mili-giây và mở rộng ngang gần như vô hạn
    * Chọn Amazon ElastiCache (Redis/Valkey hoặc Memcached) cho lớp cache đọc dưới mili-giây, quản lý session, bảng xếp hạng và giới hạn tần suất phân tán
  * Quy hoạch cơ chế mở rộng kết nối và xác thực CSDL:
    * Đánh giá vai trò RDS Proxy trong gộp kết nối TCP từ hàm serverless/microservice để tránh cạn kiệt pool kết nối CSDL quan hệ
    * Phân biệt xác thực IAM Database Authentication (token tạm thời) với xoay mật khẩu tự động qua AWS Secrets Manager

* **Kỹ thuật Amazon RDS & Amazon Aurora:**
  * Thiết kế High Availability và Disaster Recovery cho hệ thống dữ liệu quan hệ:
    * Phân biệt rõ RDS Multi-AZ synchronous standby (tự động chuyển đổi DNS trong 60–120 giây, RPO bằng 0) với Read Replicas bất đồng bộ (tối đa 15 bản sao chia tải đọc và nâng cấp thành master khi DR liên Region)
    * Thành thạo Automated Backups (lưu `1–35` ngày kèm log giao dịch trên S3 phục vụ Point-in-Time Recovery theo từng giây) so với Manual Snapshots tồn tại độc lập
    * Hiểu kiến trúc tách rời lớp lưu trữ của Amazon Aurora: nhân bản 6 bản sao qua 3 AZ tự phục hồi tới `128 TiB`, Aurora Serverless v2 tự co giãn ACUs và Global Database độ trễ dưới 1 giây
  * Triển khai và kiểm chứng thực tế RDS cô lập:
    * Khởi tạo RDS (`--no-publicly-accessible`, mã hóa KMS) trong Isolated DB Subnet Group (`10.0.21.0/24`, `10.0.22.0/24`) chỉ cho phép kết nối từ `sg-app` qua `sg-db`
    * Kết nối qua EC2 trong Private App dùng SSM Session Manager, tạo bảng dữ liệu thử nghiệm, chụp Manual Snapshot và kiểm chứng quy trình khôi phục Snapshot/PITR

* **Thiết kế Dữ liệu & Thao tác Amazon DynamoDB:**
  * Làm chủ thiết kế khóa NoSQL, chỉ mục phụ và bài toán chi phí thông lượng:
    * Chọn Partition Key có độ phân tán cao để tránh nghẽn hot-partition và kết hợp Sort Key (`PK + SK`) cho các truy vấn theo khoảng
    * So sánh Local Secondary Indexes (LSI, dùng chung Partition Key, giới hạn `10 GB` mỗi item collection, chỉ tạo lúc lập bảng) với Global Secondary Indexes (GSI, độc lập khóa và cấu hình RCU/WCU)
    * Đối chiếu chế độ On-Demand (`PAY_PER_REQUEST`) với Provisioned RCU/WCU kèm Auto Scaling và bộ nhớ đệm DAX dưới mili-giây
  * Thực thi CRUD, chỉ mục phụ và tính năng tự động hóa DynamoDB qua AWS CLI:
    * Tạo bảng `fcaj-orders` với khóa tổ hợp (`CustomerId`, `OrderDate`) và GSI `StatusIndex`
    * Thực hành `aws dynamodb put-item`, `get-item`, `query` và `update-item` kèm `ConditionExpression`, khẳng định hiệu quả vượt trội của `Query` so với `Scan`
    * Bật TTL (`expiresAt`) tự động xóa bản ghi hết hạn không tốn WCU và DynamoDB Streams (`NEW_AND_OLD_IMAGES`) phục vụ xử lý sự kiện CDC

* **Bộ nhớ đệm Tốc độ cao với Amazon ElastiCache:**
  * Thiết kế lớp caching giảm tải cho cơ sở dữ liệu gốc:
    * So sánh ElastiCache for Redis/Valkey (hỗ trợ Multi-AZ replication, lưu AOF/RDB, sorted sets, Pub/Sub) và Memcached (chia mảnh đa luồng đơn giản)
    * Áp dụng mẫu Cache-Aside (nạp lười khi cache miss kết hợp TTL jitter ngẫu nhiên) và Write-Through đồng bộ dữ liệu, đồng thời phòng tránh cache stampede

* **Điểm chính rút ra:**
  * Hình thành tư duy chọn đúng cơ sở dữ liệu chuyên biệt theo mẫu truy vấn thay vì ép mọi bài toán vào một hệ quản trị quan hệ duy nhất
  * Áp dụng cô lập mạng nghiêm ngặt cho lớp dữ liệu (`--no-publicly-accessible`, Isolated DB Subnets, Security Group chaining) song song với sao lưu PITR và Snapshot
  * Thành thạo thiết kế khóa tổ hợp DynamoDB, GSI, Streams và thao tác điều kiện qua AWS CLI
  * Chuẩn bị sẵn kho dữ liệu bền vững và DynamoDB Streams làm nền tảng cho API Serverless và kiến trúc hướng sự kiện ở tuần 7
