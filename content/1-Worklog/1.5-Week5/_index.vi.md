---
title: "Worklog Tuần 5"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* So sánh các loại Elastic Load Balancing (ALB, NLB, GWLB) theo tầng OSI, khả năng định tuyến, độ trễ và bảo toàn IP nguồn.
* Cấu hình Application Load Balancer (ALB) gồm Listener, quy tắc định tuyến theo path/host, Target Groups, Health Checks và Deregistration Delay.
* Chuẩn hóa triển khai máy chủ phi trạng thái (stateless) bằng EC2 Launch Templates phân phiên bản và User Data tự động.
* Thiết kế tầng compute tự phục hồi và tự co giãn với EC2 Auto Scaling Groups (ASG) sử dụng Target Tracking, Step và Scheduled Scaling.
* Triển khai ALB trong Public Subnets điều hướng tới Private Auto Scaling Group đa AZ và kiểm chứng Scale-Out, Auto Healing, Scale-In dưới tải CPU giả lập.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc Elastic Load Balancing (ELB) và phân loại Load Balancer: <br>&emsp; + Application Load Balancer (Layer 7 HTTP/HTTPS/gRPC, định tuyến path/host, tích hợp WAF) <br>&emsp; + Network Load Balancer (Layer 4 TCP/UDP/TLS, độ trễ cực thấp, IP tĩnh, giữ nguyên IP client) <br>&emsp; + Gateway Load Balancer (Layer 3/4 GENEVE cho thiết bị tường lửa/IDS ảo nội tuyến) <br> - **Thực hành:** <br>&emsp; + Thiết kế kiến trúc đặt internet-facing ALB trên 2 Public Subnets (`10.0.1.0/24`, `10.0.2.0/24`) <br>&emsp; + Cấu hình Security Group chaining: `sg-alb` (`80`/`443` từ `0.0.0.0/0`) -> `sg-app` (chỉ nhận từ `sg-alb`) <br>&emsp; + Tạo Target Group (kiểu `instance`) với tham số kiểm tra sức khỏe `/health` HTTP `200` | 26/10/2026 | 26/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu định tuyến nâng cao của ALB, Cross-Zone balancing và giữ phiên: <br>&emsp; + Thứ tự đánh giá Listener rules: host-based (`api.domain`), path-based (`/api/*`), header/query matching <br>&emsp; + Cơ chế Cross-Zone Load Balancing giữa ALB và NLB khi số lượng instance các AZ không đều <br>&emsp; + Sticky Sessions (cookie `AWSALB` theo thời lượng hoặc cookie ứng dụng) và Deregistration Delay <br> - **Thực hành:** <br>&emsp; + Triển khai internet-facing ALB với Listener HTTP (`80`) và quy tắc định tuyến theo đường dẫn (`/v1/*` và mặc định) <br>&emsp; + Tinh chỉnh Target Group Health Check (Interval `15s`, Healthy `2`, Unhealthy `2`, Deregistration Delay `30s`) <br>&emsp; + Kiểm tra các header `X-Forwarded-For` và `X-Forwarded-Proto` nhận được tại máy chủ backend | 27/10/2026 | 27/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu EC2 Launch Templates và nền tảng Auto Scaling Group (ASG): <br>&emsp; + Quản lý phiên bản Launch Templates, bắt buộc IMDSv2, IAM Instance Profiles và mã hóa EBS mặc định <br>&emsp; + Các ngưỡng dung lượng ASG (`Min`, `Desired`, `Max`), cân bằng lại AZ và Termination Policies <br>&emsp; + So sánh Health Check Type (`EC2` status checks so với `ELB` application checks) và tinh chỉnh Grace Period <br> - **Thực hành:** <br>&emsp; + Tạo Launch Template phiên bản `v1` dùng Amazon Linux 2023, cài Nginx và `stress-ng` qua User Data <br>&emsp; + Triển khai ASG trên 2 Private App Subnets (`Min=2, Desired=2, Max=4`) gắn vào ALB Target Group <br>&emsp; + Chuyển ASG Health Check Type sang `ELB` với `120s` Grace Period và kiểm chứng ALB chia tải đều cả 2 AZ | 28/10/2026 | 28/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu chính sách Auto Scaling, Warm Pools và vòng đời instance: <br>&emsp; + Co giãn động: Target Tracking so với Step Scaling và chu kỳ cooldown của Simple Scaling <br>&emsp; + Scheduled Scaling cho khung giờ cao điểm dự báo trước và Predictive Scaling dựa trên ML <br>&emsp; + ASG Warm Pools giúp khởi động nhanh ứng dụng nặng và Instance Refresh cập nhật cuốn chiếu <br> - **Thực hành:** <br>&emsp; + Gắn Target Tracking Scaling Policy giữ mức Average CPU Utilization ở `50%` trên toàn ASG <br>&emsp; + Kết nối vào một instance trong ASG qua SSM Session Manager và chạy `stress-ng --cpu 2 --timeout 300s` <br>&emsp; + Theo dõi chuyển trạng thái CloudWatch Alarm, ASG Scale-Out lên 3–4 máy và tự động Scale-In sau khi hạ tải | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu kiểm thử Auto Healing, nâng cấp zero-downtime và chuẩn thiết kế stateless: <br>&emsp; + Phân biệt khôi phục lỗi phần cứng EC2 với thay thế lỗi ứng dụng HTTP `5xx` qua ELB health check <br>&emsp; + Phát hành thay đổi AMI/User Data bằng Launch Template `v2` + ASG Instance Refresh (`MinHealthyPercentage: 50`) <br>&emsp; + Best practices cho tầng compute stateless (tách session và tệp ra ElastiCache/EFS/S3) <br> - **Thực hành:** <br>&emsp; + Chủ động tắt Nginx hoặc terminate một EC2 đang chạy trong ASG để đo thời gian Auto Healing thay máy mới <br>&emsp; + Tạo Launch Template `v2` và chạy ASG Instance Refresh kết hợp curl liên tục để xác nhận không gián đoạn HTTP <br>&emsp; + Thu gọn ASG về `0` và xóa bỏ ALB cùng Launch Template sau khi hoàn tất đo kiểm | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 5:

* **Kiến trúc Elastic Load Balancing (ELB):**
  * Lựa chọn và cấu hình đúng loại Load Balancer theo tầng mạng OSI:
    * Đối chiếu Application Load Balancer (Layer 7 HTTP/HTTPS/gRPC, định tuyến path/host, chèn header `X-Forwarded-For`, tích hợp WAF), Network Load Balancer (Layer 4 TCP/UDP/TLS, IP tĩnh theo AZ, bảo toàn IP client) và Gateway Load Balancer (Layer 3/4 GENEVE cho tường lửa ảo)
    * Bật Cross-Zone Load Balancing trên ALB (mặc định bật và miễn phí truyền tải liên AZ) so với quy tắc tính phí liên AZ tùy chọn trên NLB
    * Đánh giá Sticky Sessions (cookie `AWSALB` theo thời lượng hoặc cookie ứng dụng) so với kiến trúc định tuyến ngang không trạng thái
  * Gia cố bảo mật đầu vào và cơ chế kiểm tra sức khỏe Target Group:
    * Áp dụng Security Group chaining chặt chẽ (`0.0.0.0/0` -> `sg-alb:80/443` -> `sg-app:80`), khiến toàn bộ Private App EC2 không thể bị truy cập trực tiếp từ internet
    * Cấu hình Target Group health check (`HTTP /health`, Interval `15s`, Timeout `5s`, Healthy/Unhealthy threshold `2`, Deregistration Delay `30s`) để phát hiện lỗi nhanh và rút kết nối an toàn
    * Cấu hình ALB Listener rules xử lý host header, tiền tố đường dẫn (`/v1/*`) và chuyển hướng HTTP sang HTTPS mã `301`

* **Launch Templates & Máy chủ Stateless:**
  * Chuẩn hóa quy trình cấp phát máy chủ đồng nhất bằng EC2 Launch Templates:
    * Tạo các phiên bản Launch Templates (`v1`, `v2`) đóng gói Golden AMI ID, cấu hình `t3.micro`, `sg-app`, Instance Profile `AmazonSSMManagedInstanceCore`, IMDSv2 (`HttpTokens: required`) và ổ `gp3` mã hóa
    * Viết `cloud-init` User Data cài đặt Nginx, trả về thông tin AZ/Instance ID để kiểm chứng chia tải và cài sẵn `stress-ng` phục vụ đo kiểm năng lực
    * Thay thế Launch Configurations cũ bằng Launch Templates để hỗ trợ quản lý phiên bản và chính sách mixed-instance
  * Thực hiện nâng cấp cụm máy chủ không gián đoạn:
    * Triển khai Launch Template `v2` thông qua ASG Instance Refresh với `MinHealthyPercentage=50`, giữ phản hồi HTTP `200` liên tục suốt quá trình thay thế máy chủ

* **Auto Scaling Groups & Chính sách Co giãn Động:**
  * Xây dựng tầng compute đàn hồi đa AZ có khả năng tự phục hồi:
    * Cấu hình ASG chạy trên 2 Private App Subnets (`10.0.11.0/24`, `10.0.12.0/24`) với `Min=2`, `Desired=2`, `Max=4` đủ sức chịu lỗi mất nguyên một AZ
    * Chuyển Health Check Type sang `ELB` kèm `120s` Health Check Grace Period để ASG tự thay thế instance khi tiến trình web bị treo dù phần cứng EC2 vẫn chạy
    * Phân biệt Target Tracking (giữ ngưỡng chỉ số mục tiêu), Step Scaling (co giãn theo bậc ngưỡng alarm), Scheduled Scaling (đỉnh tải dự báo trước), Predictive Scaling (dự báo ML) và Warm Pools (khởi tạo sẵn ở trạng thái stopped)
  * Kiểm chứng thực tế quá trình chịu tải và phục hồi sự cố:
    * Kích hoạt Scale-Out bằng tải CPU giả lập (`stress-ng --cpu 2 --timeout 300s`) vượt ngưỡng Target Tracking `50%`
    * Ghi nhận ASG tự động Scale-In sau khoảng ổn định mặc định `300s` khi mức CPU hạ và tự động thay thế node mới (Auto Healing) sau khi chấm dứt một máy đang chạy

* **Best Practices về Tính sẵn sàng cao (High Availability):**
  * Tuân thủ các nguyên tắc kiến trúc bắt buộc cho mở rộng theo chiều ngang:
    * Đảm bảo tầng ứng dụng hoàn toàn stateless: đưa dữ liệu phiên sang kho ngoài (DynamoDB/ElastiCache) và tệp tải lên sang S3/EFS thay vì lưu trên EBS cục bộ
    * Đặt Health Check Grace Period lớn hơn thời gian khởi tạo `cloud-init` để tránh vòng lặp terminate nhầm máy mới đang cài đặt
    * Cấu hình ASG Termination Policies (`OldestLaunchTemplate` / cân bằng AZ mặc định) để giữ tỷ lệ phân bổ đều qua các AZ khi Scale-In
  * Thực hiện kỷ luật dọn dẹp tài nguyên lab sạch sẽ:
    * Thu gọn ASG về `0` và xóa bỏ ALB, Target Group cùng các phiên bản Launch Template sau khi kết thúc đo kiểm

* **Điểm chính rút ra:**
  * Chuyển đổi từ mô hình máy chủ đơn lẻ dễ gián đoạn sang kiến trúc Multi-AZ tự phục hồi và tự co giãn đứng sau Elastic Load Balancing
  * Trực tiếp kiểm chứng cách Security Group chaining, ELB health checks và Target Tracking ASG phản ứng tự động trước đột biến lưu lượng và lỗi node
  * Nhận thức rõ rằng cụm EC2 co giãn động cần hệ quản trị cơ sở dữ liệu tập trung đa AZ thay vì cài đặt database cục bộ trên từng máy
  * Chuẩn bị tầng Private App sẵn sàng kết nối an toàn xuống các dịch vụ cơ sở dữ liệu chuyên biệt ở tuần 6
