---
title: "Worklog Tuần 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Làm chủ kiến trúc máy chủ ảo Amazon EC2, cách chọn Instance Family, quy hoạch vCPU/RAM và các mô hình tính giá.
* Hiểu rõ vòng đời Amazon Machine Image (AMI), chuẩn hóa Golden AMI và tự động hóa cài đặt bằng EC2 User Data.
* Thiết kế lưu trữ khối bền vững với các loại Amazon EBS volume, Snapshots và mã hóa bằng AWS KMS.
* Triển khai cơ chế truy cập quản trị không cần Bastion hay khóa SSH bằng AWS Systems Manager Session Manager, IAM Instance Profiles và IMDSv2.
* Thực hành khởi chạy EC2 Linux trong Public và Private Subnets, gắn EBS volume và tự động chạy dịch vụ web.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc Amazon EC2, các dòng instance và mô hình giá: <br>&emsp; + General Purpose (`t3`, `m6i`), Compute (`c6i`), Memory (`r6i`) và Storage (`i3`) <br>&emsp; + Kiến trúc Nitro System hypervisor và cơ chế gắn Elastic Network Interface (ENI) <br>&emsp; + So sánh On-Demand, Savings Plans, Reserved Instances và Spot Instances <br> - **Thực hành:** <br>&emsp; + Đối chiếu chi phí theo Region và cơ chế tích lũy CPU Credit trên AWS Pricing Calculator <br>&emsp; + Khởi chạy instance `t3.micro` Amazon Linux 2023 trong Public Subnet với Security Group chặt chẽ <br>&emsp; + Kiểm tra metadata từ bên trong máy chủ bằng lệnh curl sử dụng token IMDSv2 | 05/10/2026 | 05/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu vòng đời AMI, khởi tạo bằng User Data và gia cố IMDSv2: <br>&emsp; + AWS Quick Start AMIs, AWS Marketplace và quy trình đóng gói Golden AMI nội bộ <br>&emsp; + Luồng thực thi `cloud-init` và các giới hạn kích thước, tần suất chạy của EC2 User Data <br>&emsp; + Phòng chống lỗ hổng SSRF từ IMDSv1 bằng cách bắt buộc IMDSv2 (`HttpTokens: required`) <br> - **Thực hành:** <br>&emsp; + Viết bash script User Data tự động cập nhật gói hệ thống và cài đặt web server Nginx <br>&emsp; + Bắt buộc IMDSv2 qua AWS CLI bằng lệnh `aws ec2 modify-instance-metadata-options` <br>&emsp; + Kiểm tra truy cập HTTP thực tế và đọc log `/var/log/cloud-init-output.log` để chẩn đoán khởi tạo | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu kiến trúc Amazon EBS, Snapshots và cơ chế mã hóa: <br>&emsp; + Hiệu năng IOPS/throughput giữa nhóm SSD (`gp3`, `io2`) và HDD (`st1`, `sc1`) <br>&emsp; + Tính gắn chặt theo Availability Zone của EBS và khả năng di chuyển đa AZ qua Snapshot <br>&emsp; + Mã hóa dữ liệu tĩnh EBS bằng AWS KMS và khái niệm Fast Snapshot Restore (FSR) <br> - **Thực hành:** <br>&emsp; + Tạo một EBS volume `gp3` có mã hóa (tùy chỉnh IOPS/throughput) cùng AZ với EC2 instance <br>&emsp; + Gắn ổ đĩa, định dạng `mkfs.xfs`, mount vào `/data` và cấu hình UUID trong `/etc/fstab` <br>&emsp; + Chụp incremental EBS Snapshot và tạo Golden AMI từ instance đã cấu hình hoàn chỉnh | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu các phương thức truy cập EC2 từ xa và IAM Instance Profiles: <br>&emsp; + So sánh Key Pair + SSH truyền thống, EC2 Instance Connect và Systems Manager (SSM) Session Manager <br>&emsp; + Loại bỏ port 22 inbound và bastion host nhờ kênh điều khiển outbound của SSM Agent <br>&emsp; + Sử dụng IAM Instance Profile cấp STS credentials tạm thời mà không lưu key trên đĩa <br> - **Thực hành:** <br>&emsp; + Tạo IAM Role gắn policy `AmazonSSMManagedInstanceCore` và gán vào EC2 qua Instance Profile <br>&emsp; + Khởi chạy EC2 trong Private Subnet không có IP public và không mở bất kỳ inbound rule nào <br>&emsp; + Kết nối tương tác vào private instance qua SSM Session Manager từ Console và AWS CLI | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu Elastic IP, vòng đời trạng thái EC2 và vệ sinh tài nguyên Compute: <br>&emsp; + Sự khác biệt giữa Public IPv4 động khi stop/start và Elastic IP cố định cùng phí duy trì <br>&emsp; + Các trạng thái instance (`pending`, `running`, `stopping`, `stopped`, `terminated`) và Termination Protection <br>&emsp; + Khuyến nghị tối ưu từ Compute Optimizer và quy trình dọn dẹp tài nguyên nhàn rỗi <br> - **Thực hành:** <br>&emsp; + Cấp phát và gán Elastic IP để kiểm chứng tính giữ nguyên địa chỉ IP qua chu kỳ stop/start <br>&emsp; + Khởi chạy EC2 mới từ Golden AMI trong Private Subnet và kiểm tra dữ liệu tại `/data` <br>&emsp; + Gỡ và thu hồi Elastic IP, snapshot và các instance thực hành không còn dùng để tránh phát sinh phí | 09/10/2026 | 09/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 2:

* **Kiến trúc Compute EC2 & Mô hình tính giá:**
  * Thành thạo lựa chọn Instance Family và nền tảng Nitro System:
    * Phân bổ đúng dòng máy theo tải: `t3`/`m6i` (General Purpose), `c6i` (Compute Optimized), `r6i` (Memory Optimized) và `i3` (Storage Optimized)
    * Hiểu cơ chế tách tải phần cứng của AWS Nitro System cho mạng VPC, băng thông EBS và bảo mật hypervisor
    * Nắm rõ cơ chế tích lũy/tiêu hao CPU Credit của dòng T-series và rủi ro chi phí ở chế độ Unlimited
    * Phân biệt Instance Store NVMe tạm thời (mất dữ liệu khi stop/terminate) với bộ nhớ khối gắn mạng bền vững
  * Đánh giá các mô hình thanh toán EC2 để tối ưu ngân sách:
    * Áp dụng On-Demand cho môi trường thử nghiệm ngắn hạn, Spot Instances cho tác vụ chịu lỗi phi trạng thái (tiết kiệm tới 90% kèm cảnh báo thu hồi 2 phút) và Compute Savings Plans cho tải ổn định 1–3 năm
    * Nắm rõ quy tắc tính phí IPv4 công cộng và Elastic IP nhàn rỗi (`$0.005/giờ` khi không gắn vào instance đang chạy)

* **Lưu trữ Amazon EBS & Vòng đời Golden AMI:**
  * Thiết kế phân tầng lưu trữ khối phù hợp yêu cầu hiệu năng:
    * Đối chiếu `gp3` (nền `3.000 IOPS` / `125 MB/s` mở rộng độc lập tới `16.000 IOPS`), `io2` Block Express (độ trễ dưới mili-giây tới `64.000+ IOPS`), `st1` (luồng đọc ghi tuần tự lớn) và `sc1` (HDD lưu trữ lạnh)
    * Hiểu tính gắn chặt theo một AZ của EBS so với khả năng di chuyển đa AZ qua Snapshot trên S3 và Fast Snapshot Restore (FSR)
    * Bật mã hóa EBS mặc định ở cấp Region (`aws ec2 enable-ebs-encryption-by-default`) sử dụng AWS KMS
  * Thực hiện thành thạo thao tác ổ đĩa và chuẩn hóa AMI:
    * Gắn ổ `gp3` thứ hai có mã hóa, định dạng bằng `mkfs.xfs` và mount cố định tại `/data` theo UUID trong `/etc/fstab` (kèm cờ `defaults,nofail` tránh treo boot)
    * Tạo incremental EBS Snapshots và đóng gói Golden AMI (`fcaj-al2023-nginx-golden`) cài sẵn Nginx qua User Data

* **Truy cập An toàn Không Bastion & IMDSv2:**
  * Loại bỏ bề mặt tấn công SSH nhờ quản trị phiên dựa trên IAM:
    * So sánh Key Pair SSH, EC2 Instance Connect (cấp khóa SSH tạm 60 giây) và AWS Systems Manager Session Manager
    * Gắn IAM Instance Profile chứa `AmazonSSMManagedInstanceCore` giúp SSM Agent kết nối outbound HTTPS (`443`) mà không cần mở port `22` inbound
    * Truy cập trực tiếp EC2 trong Private Subnet bằng `aws ssm start-session --target <instance-id>` và ghi nhật ký kiểm toán vào CloudTrail
  * Bảo vệ lớp metadata máy chủ trước kỹ thuật tấn công SSRF:
    * Bắt buộc chế độ IMDSv2 (`HttpTokens: required`, `HttpPutResponseHopLimit: 1`) trên toàn bộ instance bằng `aws ec2 modify-instance-metadata-options`

* **Khởi tạo Tự động & Best Practices Vận hành EC2:**
  * Tự động hóa cài đặt Linux đồng nhất và quản lý định danh mạng:
    * Viết script `cloud-init` User Data tự động cập nhật gói hệ thống, cấu hình Nginx và kiểm tra log `/var/log/cloud-init-output.log` để chẩn đoán lỗi
    * Phân biệt cơ chế cấp lại Public IPv4 động sau chu kỳ stop/start với địa chỉ cố định của Elastic IP
  * Áp dụng các rào chắn an toàn và kỷ luật tối ưu chi phí vận hành:
    * Bật Termination Protection (`--disable-api-termination`) cho các máy chủ lưu trạng thái và nắm rõ các trạng thái vòng đời (`pending`, `running`, `stopping`, `stopped`, `terminated`)
    * Rà soát và xóa bỏ EBS unattached, snapshot thừa và Elastic IP không còn dùng sau khi kết thúc bài lab

* **Điểm chính rút ra:**
  * Thành thạo lựa chọn cấu hình EC2, gắn lưu trữ EBS mã hóa và tự động hóa cài đặt môi trường Linux bằng User Data và Golden AMI
  * Thay thế mô hình SSH/bastion truyền thống bằng IAM Instance Profiles, IMDSv2 và AWS Systems Manager Session Manager đạt chuẩn bảo mật cao
  * Nhận diện được hạn chế của kiến trúc VPC đơn giản khi mở rộng sang kết nối liên VPC và truy cập dịch vụ AWS nội bộ không qua NAT Gateway
  * Chuẩn bị sẵn sàng các workload EC2 để tích hợp vào hạ tầng mạng Multi-AZ 3 tầng, Transit Gateway và PrivateLink ở tuần 3
