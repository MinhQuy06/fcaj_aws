---
title: "Worklog Tuần 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Hòa nhập chương trình First Cloud AI Journey (FCAJ) và nắm vững AWS Global Infrastructure cùng Shared Responsibility Model.
* Khởi tạo tài khoản AWS Free Tier an toàn với Root MFA, tài khoản IAM Admin riêng biệt và cấu hình AWS CLI v2.
* Thành thạo cơ chế phân quyền AWS IAM, logic đánh giá policy và nguyên tắc Least Privilege.
* Thiết lập cơ chế kiểm soát chi phí chủ động bằng AWS Budgets, CloudWatch billing alarms, Cost Explorer và Cost Allocation Tags.
* Thiết kế và triển khai Custom VPC nền tảng gồm Public/Private Subnets trên Multi-AZ, Internet Gateway, NAT Gateway và tường lửa hai lớp.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu quy định chương trình FCAJ, AWS Global Infrastructure và Shared Responsibility Model: <br>&emsp; + Regions, Availability Zones (AZs), Local Zones và Edge Locations <br>&emsp; + Bảo mật "of" the Cloud (AWS) so với bảo mật "in" the Cloud (Khách hàng) <br>&emsp; + Các nhóm dịch vụ cốt lõi: Compute, Storage, Networking và Database <br> - **Thực hành:** <br>&emsp; + Làm quen thành viên FCAJ và thiết lập workspace tài liệu thực tập <br>&emsp; + Kiểm tra chọn Region và tính khả dụng dịch vụ trên AWS Management Console <br>&emsp; + Xem AWS Health Dashboard và Service Quotas cho các Region mục tiêu | 28/09/2026 | 28/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu bảo mật tài khoản AWS và nền tảng AWS CLI v2: <br>&emsp; + Giới hạn Free Tier, cách ly Root user và bật Virtual/Hardware MFA <br>&emsp; + So sánh IAM Access Keys với thông tin xác thực tạm thời từ IAM Identity Center <br>&emsp; + Cấu hình CLI profile, định dạng output (json, table, text) và bộ lọc JMESPath `--query` <br> - **Thực hành:** <br>&emsp; + Tạo tài khoản AWS Free Tier, bật Root MFA và tạo IAM Admin user riêng <br>&emsp; + Cài đặt AWS CLI v2 và cấu hình profile bằng `aws configure` <br>&emsp; + Kiểm tra danh tính và danh sách Region bằng `aws sts get-caller-identity` và `aws ec2 describe-regions` | 29/09/2026 | 29/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu kiến trúc AWS IAM và cơ chế đánh giá policy: <br>&emsp; + IAM Users, Groups, Roles và trust relationships (AssumeRole) <br>&emsp; + Phân biệt AWS Managed, Customer Managed và Inline Policies <br>&emsp; + Logic đánh giá Explicit Deny, Allow và nguyên tắc Least Privilege <br> - **Thực hành:** <br>&emsp; + Tạo các IAM Groups (`Developers`, `ReadOnlyAuditors`) kèm điều kiện bắt buộc MFA <br>&emsp; + Viết Customer Managed Policy giới hạn quyền theo Region và resource tags <br>&emsp; + Kiểm thử quyền bằng IAM Policy Simulator và thực hiện chuyển đổi IAM Role | 30/09/2026 | 30/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu quản trị tài chính đám mây và kiểm soát chi phí AWS: <br>&emsp; + Các loại AWS Budgets: Cost, Usage, Reservation và Savings Plans <br>&emsp; + CloudWatch Billing Alarms tại `us-east-1` và thông báo email qua SNS <br>&emsp; + Bộ lọc Cost Explorer và User-Defined Cost Allocation Tags <br> - **Thực hành:** <br>&emsp; + Bật quyền truy cập Billing and Cost Management cho IAM user/role <br>&emsp; + Tạo Zero-Spend Budget và Monthly Cost Budget với các ngưỡng cảnh báo 50%, 80%, 100% <br>&emsp; + Cấu hình CloudWatch billing alarm kết nối SNS topic và kích hoạt Cost Allocation Tags | 01/10/2026 | 01/10/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu kiến thức nền tảng về mạng Amazon VPC: <br>&emsp; + Ký pháp CIDR, quy hoạch subnet IPv4 và 5 địa chỉ IP dự phòng của AWS mỗi subnet <br>&emsp; + Internet Gateway (IGW), NAT Gateway và nguyên tắc Longest Prefix Match trong Route Table <br>&emsp; + Phòng vệ chiều sâu với Security Groups (stateful) và Network ACLs (stateless) <br> - **Thực hành:** <br>&emsp; + Tạo Custom VPC (`10.0.0.0/16`) với Public Subnet (`10.0.1.0/24`) và Private Subnet (`10.0.2.0/24`) trên 2 AZ <br>&emsp; + Gắn IGW, triển khai NAT Gateway kèm Elastic IP trong Public Subnet và cấu hình Route Tables <br>&emsp; + Tạo Security Groups chuẩn, quy tắc NACL tùy chỉnh và kiểm tra đường truyền bằng VPC Reachability Analyzer | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 1:

* **Nền tảng AWS (AWS Foundations):**
  * Nắm vững thiết kế AWS Global Infrastructure và cơ chế cô lập lỗi:
    * Hiểu cách mỗi Region bao gồm tối thiểu 3 Availability Zones độc lập kết nối bằng cáp quang độ trễ thấp
    * Liên hệ vai trò của Edge Locations và Regional Edge Caches với phân giải DNS và cache nội dung
    * Đánh giá độ phủ dịch vụ và yêu cầu tuân thủ dữ liệu giữa các Region (ví dụ: `ap-southeast-1` so với `us-east-1`)
  * Áp dụng AWS Shared Responsibility Model theo từng lớp dịch vụ:
    * Phân định rõ trách nhiệm của AWS về hạ tầng vật lý, lớp ảo hóa và control plane được quản lý
    * Xác định trách nhiệm của khách hàng về vá lỗi hệ điều hành, cấu hình IAM, tường lửa mạng và mã hóa dữ liệu
  * Phân loại các nhóm dịch vụ AWS cốt lõi phục vụ thiết kế kiến trúc:
    * Compute (EC2, Lambda, ECS), Storage (S3, EBS, EFS), Networking (VPC, Route 53, CloudFront) và Database (RDS, DynamoDB)
    * Đánh giá đánh đổi giữa dịch vụ managed và unmanaged dựa trên chi phí vận hành và khả năng mở rộng

* **Thiết lập Tài khoản & AWS CLI:**
  * Khởi tạo và gia cố an toàn cho tài khoản AWS Free Tier phục vụ công việc hằng ngày:
    * Bật Virtual MFA cho tài khoản Root và tách biệt hoàn toàn Root khỏi tác vụ vận hành thường nhật
    * Bật quyền truy cập Billing Preferences cho IAM và kích hoạt cảnh báo ngưỡng Free Tier
  * Chuẩn hóa thao tác tự động từ terminal với AWS CLI v2:
    * Cài đặt AWS CLI v2 và cấu hình profile (`aws configure --profile fcaj-admin`) với Region mặc định `ap-southeast-1`
    * Xác thực danh tính, Account ID và ARN đang hoạt động bằng `aws sts get-caller-identity`
    * Thành thạo truy vấn dữ liệu có cấu trúc với `--output table` và bộ lọc JMESPath `--query` (`aws ec2 describe-availability-zones`)

* **Làm chủ Bảo mật IAM:**
  * Thiết kế phân cấp danh tính tuân thủ nguyên tắc Least Privilege:
    * Tổ chức người dùng vào các IAM Groups (`Admins`, `Developers`, `ReadOnlyAuditors`) thay vì gán policy trực tiếp cho từng user
    * Cấu hình IAM Roles kèm trust policy cấp credentials tạm thời từ STS thay cho access key tĩnh dài hạn
  * Thành thạo các loại IAM Policy và cơ chế đánh giá quyền:
    * So sánh AWS Managed Policies, Customer Managed Policies và Inline Policies về khả năng tái sử dụng và quản trị vòng đời
    * Viết JSON policy ép buộc điều kiện `aws:MultiFactorAuthPresent` và `aws:RequestedRegion`
    * Kiểm chứng thứ tự ưu tiên `Explicit Deny` > `Explicit Allow` > `Implicit Deny` trên IAM Policy Simulator

* **Quản trị Chi phí với AWS Budgets:**
  * Triển khai lớp giám sát hóa đơn đa tầng và rào chắn chi tiêu tự động:
    * Phân biệt các loại AWS Budgets (Cost Budgets, Usage Budgets, Reservation và Savings Plans utilization)
    * Thiết lập Monthly Cost Budget với cảnh báo thực tế và dự báo ở các mức `50%`, `80%`, `100%` gửi qua SNS email
    * Tạo CloudWatch Billing Metric Alarm tại `us-east-1` (`USD` EstimatedCharges) để phát hiện chi phí bất thường sớm
  * Chuẩn hóa gắn thẻ tài nguyên phục vụ hạch toán FinOps:
    * Kích hoạt User-Defined Cost Allocation Tags (`Environment`, `Project`, `Owner`) trong Billing Console
    * Khai thác Cost Explorer lọc theo Service, Linked Account, Tag và Usage Type

* **VPC Networking Cơ bản:**
  * Hiểu sâu quy hoạch dải IPv4 CIDR và các thành phần định tuyến VPC cốt lõi:
    * Tính toán số IP khả dụng sau khi trừ 5 địa chỉ IP dự phòng của AWS trên mỗi subnet (`.0`, `.1`, `.2`, `.3`, `.255`)
    * Phân biệt Internet Gateway (NAT 1:1 cho IP public) và NAT Gateway (cấp outbound internet cho private subnet)
    * Đối chiếu Security Group stateful (chỉ luật Allow, tự động cho traffic phản hồi) với Network ACL stateless (đánh giá theo thứ tự rule Allow/Deny)
  * Xây dựng thực hành Custom VPC theo chuẩn kiến trúc production:
    * Tạo VPC `fcj-lab-vpc` (`10.0.0.0/16`) gồm Public Subnet (`10.0.1.0/24`, AZ-a) và Private Subnet (`10.0.2.0/24`, AZ-b)
    * Cấu hình tách biệt Public Route Table (`0.0.0.0/0` -> IGW) và Private Route Table (`0.0.0.0/0` -> NAT Gateway)
    * Bật VPC Flow Logs để ghi nhận luồng gói tin ACCEPT/REJECT phục vụ kiểm tra bảo mật

* **Điểm chính rút ra:**
  * Xây dựng được nền tảng AWS an toàn, nơi quản trị danh tính (IAM), kiểm soát ngân sách (Budgets/Billing Alarms) và cô lập mạng (VPC) luôn được thiết lập trước khi chạy workload
  * Hình thành thói quen thao tác song song giữa AWS Console và AWS CLI v2 theo nguyên tắc Least Privilege và gắn tag chuẩn hóa
  * Nắm vững cơ chế định tuyến subnet và tường lửa hai lớp để bảo vệ máy chủ trước khi triển khai tài nguyên Compute
  * Hoàn thiện hạ tầng VPC Multi-AZ sẵn sàng cho việc khởi chạy, bảo mật và vận hành Amazon EC2 trong tuần 2
