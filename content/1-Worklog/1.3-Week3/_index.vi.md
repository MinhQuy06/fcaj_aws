---
title: "Worklog Tuần 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Thiết kế VPC 3 tầng (3-tier) Multi-AZ chuẩn production, tách biệt rõ lớp Public Web, Private Application và Isolated Database.
* Đánh giá các mô hình kết nối liên VPC và Hybrid Cloud gồm VPC Peering, AWS Transit Gateway, Site-to-Site VPN và AWS Direct Connect.
* Loại bỏ chi phí xử lý dữ liệu qua NAT Gateway và tránh đi qua internet công cộng cho lưu lượng AWS nội bộ bằng Gateway và Interface VPC Endpoints (AWS PrivateLink).
* Áp dụng tham chiếu Security Group (SG chaining), Managed Prefix Lists và VPC Flow Logs để phân đoạn mạng và kiểm toán lưu lượng.
* Triển khai và kiểm chứng thực tế VPC 2-AZ 3 tầng kèm S3 Gateway Endpoint, VPC Peering giữa 2 VPC và VPC Flow Logs đổ về CloudWatch Logs.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu chia subnet 3 tầng Multi-AZ và phân hoạch dải CIDR: <br>&emsp; + Tách lớp Web (`10.0.1.0/24`, `10.0.2.0/24`), App (`10.0.11.0/24`, `10.0.12.0/24`) và DB (`10.0.21.0/24`, `10.0.22.0/24`) <br>&emsp; + Đặt NAT Gateway trên từng AZ để độc lập lỗi AZ so với dùng 1 NAT Gateway để tiết kiệm chi phí <br>&emsp; + Chuỗi tham chiếu Security Group (SG ID) và AWS Managed Prefix Lists <br> - **Thực hành:** <br>&emsp; + Quy hoạch CIDR IPv4 cho VPC 2-AZ 3 tầng (`10.0.0.0/16`) có dự phòng mở rộng <br>&emsp; + Tạo 6 subnet trên 2 Availability Zones kèm 3 Route Tables riêng cho Public, App và Isolated DB <br>&emsp; + Cấu hình SG chaining để App SG chỉ nhận từ Web SG và DB SG chỉ nhận từ App SG | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu kiến trúc VPC Endpoints và AWS PrivateLink: <br>&emsp; + Gateway Endpoints (S3, DynamoDB) định tuyến qua Route Table với chi phí giờ bằng 0 <br>&emsp; + Interface Endpoints (AWS PrivateLink) đặt ENI nội bộ và Private DNS ngay trong subnet <br>&emsp; + Endpoint Policies giới hạn quyền truy cập theo bucket S3 hoặc AWS Account cụ thể <br> - **Thực hành:** <br>&emsp; + Tạo S3 Gateway Endpoint gắn vào Route Table của Private App Subnet <br>&emsp; + Khởi chạy EC2 ở Private App không có NAT Gateway và kiểm chứng lệnh `aws s3 ls` chạy qua mạng nội bộ <br>&emsp; + Gắn VPC Endpoint Policy giới hạn chỉ cho phép truy cập đúng S3 bucket của bài lab | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsstudygroup.com/> <br> <https://000058.awsstudygroup.com/1-introduce/> |
| 4 | - Tìm hiểu VPC Peering so với kiến trúc AWS Transit Gateway: <br>&emsp; + Giới hạn điểm-nối-điểm của VPC Peering, tính không bắc cầu (non-transitive) và điều kiện không trùng CIDR <br>&emsp; + Mô hình hub-and-spoke của AWS Transit Gateway, attachments và phân tách TGW Route Tables <br>&emsp; + Peering liên Region và chia sẻ tài nguyên liên tài khoản qua AWS Resource Access Manager (RAM) <br> - **Thực hành:** <br>&emsp; + Tạo VPC thứ hai (`10.1.0.0/16`) và thiết lập kết nối VPC Peering với `10.0.0.0/16` <br>&emsp; + Cập nhật Route Tables và Security Groups ở cả hai VPC để thông tuyến nội bộ <br>&emsp; + Kiểm tra kết nối riêng tư (`ping`/`curl`) giữa các EC2 qua peering và kiểm chứng tính không bắc cầu | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu Hybrid Cloud Connectivity (VPN & Direct Connect) và VPC Flow Logs: <br>&emsp; + AWS Site-to-Site VPN (Virtual Private Gateway, Customer Gateway, IPsec tunnels, định tuyến BGP) <br>&emsp; + AWS Direct Connect (cáp quang riêng, Private/Public/Transit VIFs) và cơ chế dự phòng MACsec/VPN <br>&emsp; + Cấu trúc bản ghi VPC Flow Logs (`ACCEPT`/`REJECT`), chu kỳ tổng hợp và đích lưu CloudWatch/S3 <br> - **Thực hành:** <br>&emsp; + Bật VPC Flow Logs cho VPC 3 tầng để đẩy log về một CloudWatch Log Group riêng <br>&emsp; + Tạo lưu lượng hợp lệ và lưu lượng bị chặn có chủ đích giữa Web, App và Peered EC2 <br>&emsp; + Truy vấn Flow Logs bằng CloudWatch Logs Insights để lọc các gói `REJECT` theo cổng nguồn/đích | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu chẩn đoán mạng nâng cao và kiểm toán bảo mật VPC: <br>&emsp; + Phân tích đồ thị định tuyến bằng VPC Reachability Analyzer để bắt lỗi định tuyến bất đối xứng hoặc NACL <br>&emsp; + Sử dụng Network Access Analyzer để phát hiện các đường truy cập internet không mong muốn <br>&emsp; + Thiết kế phân giải DNS mô hình hub-and-spoke với Route 53 Resolver Inbound/Outbound Endpoints <br> - **Thực hành:** <br>&emsp; + Chạy kiểm tra VPC Reachability Analyzer từ Internet Gateway đến App Subnet và xuyên qua VPC Peering <br>&emsp; + Cố tình cấu hình thiếu dải ephemeral port (`1024-65535`) trên NACL và dùng analyzer chẩn đoán nguyên nhân chặn <br>&emsp; + Thu hồi peering connection, NAT Gateway phụ và EC2 thực hành sau khi lưu trữ log kiểm tra | 16/10/2026 | 16/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 3:

* **Kiến trúc VPC 3 Tầng Multi-AZ:**
  * Thiết kế phân tầng mạng chịu lỗi cao và cô lập chặt chẽ theo lớp ứng dụng:
    * Phân hoạch dải `10.0.0.0/16` trên 2 Availability Zones thành Public Web (`10.0.1.0/24`, `10.0.2.0/24`), Private App (`10.0.11.0/24`, `10.0.12.0/24`) và Isolated DB (`10.0.21.0/24`, `10.0.22.0/24`), đồng thời chừa dải CIDR dự phòng cho mở rộng
    * Giữ Isolated DB Route Tables hoàn toàn tách biệt khỏi IGW và NAT Gateway (chỉ có route `local` nội bộ VPC)
    * Đánh giá mô hình đặt NAT Gateway độc lập trên từng AZ (chịu lỗi mất nguyên AZ) so với 1 NAT Gateway để tiết kiệm chi phí môi trường thử nghiệm
  * Triển khai phân đoạn mạng dựa trên danh tính tài nguyên:
    * Cấu hình Security Group chaining (`sg-web` -> `sg-app` -> `sg-db`) giúp luật tường lửa tự động bám theo IP private động
    * Áp dụng AWS Managed Prefix Lists (như `com.amazonaws.ap-southeast-1.s3`) và Customer Managed Prefix Lists để quản lý tập trung dải IP dùng chung giữa Security Groups và Route Tables

* **VPC Endpoints & AWS PrivateLink:**
  * Loại bỏ đường đi qua internet công cộng và phí lưu lượng NAT Gateway cho API nội bộ AWS:
    * Đối chiếu Gateway Endpoints (miễn phí giờ/GB qua Route Table prefix cho S3 và DynamoDB) với Interface Endpoints (AWS PrivateLink dùng ENI tính phí giờ/GB cho SSM, STS, KMS, ECR, Secrets Manager)
    * Bật `enableDnsHostnames` và `enableDnsSupport` để tên miền dịch vụ AWS tự phân giải về địa chỉ IP riêng của ENI nội bộ
  * Kiểm chứng truy cập S3 nội bộ và chính sách kiểm soát endpoint:
    * Triển khai S3 Gateway Endpoint (`com.amazonaws.ap-southeast-1.s3`) gắn vào Private App Route Table thông qua managed prefix list của dịch vụ
    * Kiểm chứng EC2 trong Private App (không có route đi NAT Gateway) gọi `aws s3 ls` thành công qua mạng backbone AWS
    * Áp dụng VPC Endpoint Policy tuân thủ Least Privilege chỉ cho phép truy cập đúng S3 bucket phục vụ thực hành

* **Kết nối Liên VPC & Hybrid Cloud:**
  * Nắm vững thiết kế mở rộng mạng đa VPC và các giới hạn định tuyến:
    * Phân tích hạn chế của VPC Peering: không hỗ trợ định tuyến bắc cầu (`A-B` và `B-C` không suy ra `A-C`), cấm trùng dải CIDR và độ phức tạp kết nối lưới `n*(n-1)/2`
    * Thiết kế mô hình hub-and-spoke với AWS Transit Gateway (TGW) chia tách Route Domains (`Prod`, `Shared-Services`, `Inspection`) và tập trung hóa Egress VPC kiểm tra lưu lượng
    * Nắm rõ vai trò AWS Resource Access Manager (RAM) trong chia sẻ subnet và kết nối Transit Gateway giữa các tài khoản trong AWS Organizations
  * Thiết lập peering liên VPC và nắm vững kiến trúc kết nối Hybrid:
    * Kết nối hai VPC `10.0.0.0/16` và `10.1.0.0/16` qua VPC Peering, cập nhật Route Tables đối xứng và kiểm thông tuyến
    * Đối chiếu Site-to-Site VPN (CGW, VGW/TGW, hai tunnel IPsec dự phòng, BGP ASN) với AWS Direct Connect (đường truyền riêng `1Gbps–100Gbps`, Private/Public/Transit VIFs, VPN dự phòng failover)

* **Giám sát Lưu lượng & Chẩn đoán Mạng:**
  * Vận hành khả năng quan sát lưu lượng và kiểm chứng đường truyền tự động:
    * Đẩy VPC Flow Logs (`version`, `srcaddr`, `dstaddr`, `dstport`, `protocol`, `action`) chu kỳ 1 phút về CloudWatch Logs
    * Viết truy vấn CloudWatch Logs Insights lọc các gói `REJECT` để phân biệt nhanh lỗi chặn tại Security Group hay Network ACL
    * Dùng VPC Reachability Analyzer phát hiện lỗi thiếu dải ephemeral ports (`1024–65535`) trên NACL stateless và rà soát phạm vi phơi nhiễm internet bằng Network Access Analyzer

* **Điểm chính rút ra:**
  * Chuyển dịch từ mạng VPC cơ bản sang kiến trúc doanh nghiệp Multi-AZ 3 tầng, tối ưu chi phí bằng PrivateLink và thiết kế kết nối đa VPC
  * Làm chủ kỹ năng kiểm toán đường truyền, ngăn chặn bề mặt lộ lọt internet và cắt giảm cước dữ liệu NAT Gateway không cần thiết
  * Hiểu cách Transit Gateway, VPN và Direct Connect mở rộng mạng lưới kết nối nhiều tài khoản AWS với hạ tầng on-premises
  * Chuẩn bị sẵn hạ tầng subnet riêng tư và S3 endpoint để triển khai lưu trữ đối tượng, hệ thống tệp chia sẻ, CloudFront OAC và Route 53 ở tuần 4
