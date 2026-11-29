---
title: "Worklog Tuần 12"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.12 </b> "
---

### Mục tiêu tuần 12:

* Làm chủ cả 6 trụ cột của AWS Well-Architected Framework (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, Sustainability).
* Đánh giá các chiến lược Disaster Recovery (DR) gồm Backup & Restore, Pilot Light, Warm Standby và Multi-Site Active-Active theo mục tiêu RTO/RPO.
* Thiết kế và triển khai hoàn chỉnh hệ thống Capstone đầu-cuối qua IaC, kết hợp Multi-AZ VPC, tầng compute/serverless riêng tư, CSDL quản lý, CI/CD, giám sát và tường lửa WAF.
* Thực hiện kiểm tra đánh giá kiến trúc theo Well-Architected Design Review cùng kiểm thử chức năng, bảo mật và khả năng chịu lỗi toàn trình.
* Thực thi kỷ luật thu hồi FinOps toàn bộ tài nguyên phát sinh phí sau demo và tổng kết các bài học kiến trúc xuyên suốt 12 tuần thực tập.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu AWS Well-Architected Framework (6 trụ cột) và thiết kế kiến trúc Capstone: <br>&emsp; + Operational Excellence (IaC, CI/CD tự động, runbooks) và Security (IAM Least Privilege, KMS, WAF, Secrets Manager) <br>&emsp; + Reliability (cô lập Multi-AZ, ASG/ECS tự phục hồi, health checks) và Performance Efficiency (caching, CSDL chuyên biệt, CloudFront) <br>&emsp; + Cost Optimization (right-sizing, S3 Intelligent-Tiering, PrivateLink) và Sustainability (serverless, tối ưu Fargate) <br> - **Thực hành:** <br>&emsp; + Vẽ sơ đồ kiến trúc Capstone đầu-cuối bao phủ Edge, VPC, Compute, Data, CI/CD và Observability <br>&emsp; + Chốt chỉ tiêu RTO/RPO, ma trận phân quyền IAM Least Privilege và bảng phân hoạch subnet CIDR <br>&emsp; + Viết bộ template CloudFormation YAML tạo hạ tầng lõi Capstone gồm VPC 3 tầng Multi-AZ, KMS CMK, Secrets Manager và RDS/DynamoDB cô lập | 14/12/2026 | 14/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu các mô hình Disaster Recovery (DR) và triển khai tầng Lõi + Backend Capstone: <br>&emsp; + Thang chiến lược DR: Backup & Restore (RTO/RPO nhiều giờ), Pilot Light (chục phút), Warm Standby (vài phút), Multi-Site Active-Active (gần bằng 0) <br>&emsp; + Tích hợp VPC Endpoints (S3/DynamoDB Gateway + cân nhắc Interface Endpoints), Secrets Manager và backend ALB `ip`/Lambda <br>&emsp; + Kiểm tra đầu dò sức khỏe tự động và quy trình phát hành không gián đoạn <br> - **Thực hành:** <br>&emsp; + Triển khai stack mạng và cơ sở dữ liệu Capstone qua CloudFormation Change Sets <br>&emsp; + Triển khai microservice Backend (ECS Fargate sau Public ALB trong Private App Subnets hoặc API Gateway + Lambda) kết nối Secrets Manager + RDS/DynamoDB <br>&emsp; + Kiểm chứng kết nối CSDL an toàn, toàn bộ API CRUD và truy cập S3 nội bộ xuyên suốt | 15/12/2026 | 15/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu phân phối biên, bảo mật vành đai và tích hợp CI/CD cho Capstone: <br>&emsp; + Bảo vệ Frontend tĩnh trên CloudFront + OAC và origin ALB/API bằng AWS WAF Managed Rules + Rate Limiting <br>&emsp; + Tự động hóa phát hành Frontend/Backend qua CodePipeline + CodeBuild liên kết GitHub <br>&emsp; + Tập trung hóa CloudWatch Dashboards, Alarms (`5xx`, độ trễ, CPU/DLQ) và truy vết CloudTrail <br> - **Thực hành:** <br>&emsp; + Đưa Frontend tĩnh lên S3 riêng tư phân phối qua CloudFront + Origin Access Control (OAC) <br>&emsp; + Gắn AWS WAFv2 Web ACL (`AWSManagedRulesCommonRuleSet` + Rate Limit) và thiết lập CodePipeline tự động triển khai khi có commit <br>&emsp; + Cấu hình CloudWatch Capstone Dashboard tổng hợp và SNS topic nhận cảnh báo ngưỡng `5xx` và tài nguyên | 16/12/2026 | 16/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu phương pháp đánh giá Well-Architected Review và kiểm thử toàn trình: <br>&emsp; + Đánh giá hệ thống trên AWS Well-Architected Tool để phát hiện High Risk Issues (HRIs) và Medium Risk Issues (MRIs) <br>&emsp; + Kiểm chứng cô lập bảo mật (chặn truy cập trực tiếp DB/S3 công khai, bắt buộc IMDSv2, chặn SQLi/burst trên WAF) và khả năng tự phục hồi <br>&emsp; + Ghi nhận các đánh đổi kiến trúc, điểm nghẽn tiềm ẩn và danh mục cải tiến cho môi trường production <br> - **Thực hành:** <br>&emsp; + Chạy kịch bản kiểm thử toàn trình: tải Frontend HTTPS, thao tác API CRUD lưu bền vững, kiểm chứng WAF trả `403` khi giả lập tấn công và đọc log CloudWatch <br>&emsp; + Xác minh cô lập DB subnet và trạng thái S3 Block Public Access qua AWS CLI và VPC Reachability Analyzer <br>&emsp; + Hoàn thiện bảng rà soát 6 trụ cột Well-Architected ghi rõ các hạng mục đạt chuẩn và hướng nâng cấp tiếp theo | 17/12/2026 | 17/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu kỷ luật thu hồi FinOps sau demo và tổng kết chặng đường 12 tuần thực tập: <br>&emsp; + Nhận diện các tài nguyên âm thầm tính phí theo giờ/tháng (NAT Gateways, ALBs, RDS, Elastic IPs, Secrets Manager, KMS CMKs, ECR images) <br>&emsp; + Xóa các stack IaC theo đúng thứ tự ngược và đối soát chi phí trên AWS Cost Explorer & Billing Dashboard <br>&emsp; + Hệ thống hóa bộ tài liệu kiến trúc và bài học kinh nghiệm tổng kết chương trình FCAJ <br> - **Thực hành:** <br>&emsp; + Xuất sơ đồ kiến trúc hoàn chỉnh, ảnh chụp chỉ số CloudWatch và bằng chứng kiểm thử Capstone đưa vào báo cáo <br>&emsp; + Thu hồi toàn bộ CloudFormation stacks và CI/CD pipelines Capstone theo thứ tự ngược phụ thuộc, kiểm tra chéo các Region <br>&emsp; + Xác nhận không còn EC2/ECS/RDS/ALB/NAT Gateway/Elastic IP đang chạy gây phát sinh chi phí ngoài ý muốn | 18/12/2026 | 18/12/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 12:

* **Làm chủ AWS Well-Architected Framework & Chiến lược Disaster Recovery:**
  * Áp dụng trực tiếp cả 6 trụ cột Well-Architected để rà soát và hoàn thiện hệ thống Capstone:
    * **Operational Excellence:** 100% hạ tầng khai báo bằng CloudFormation IaC, CI/CD tự động qua GitHub + CodePipeline và logging tập trung trên CloudWatch
    * **Security:** Phân tầng Private/Isolated subnets đa AZ, Security Group chaining, IAM Least Privilege, mã hóa KMS, Secrets Manager, S3 Block Public Access + CloudFront OAC và AWS WAF
    * **Reliability:** Triển khai Multi-AZ trên 2 Availability Zones, tầng ECS Fargate/Lambda/ASG tự phục hồi, RDS Multi-AZ failover tự động và cảnh báo CloudWatch
    * **Performance Efficiency & Cost Optimization:** Cache biên CloudFront, S3 Gateway Endpoint cắt giảm phí NAT Gateway, chọn đúng kích cỡ tài nguyên và CSDL chuyên biệt
    * **Sustainability:** Kiến trúc Serverless hướng sự kiện và ECS Fargate tối ưu mật độ sử dụng, hạn chế công suất máy chủ nhàn rỗi
  * Đánh giá các phương án Disaster Recovery (DR) theo đường cong chi phí và RTO/RPO:
    * Đối chiếu `Backup & Restore` (chi phí thấp nhất, RTO/RPO tính bằng giờ), `Pilot Light` (nhân bản sẵn DB lõi, bật compute trong vài chục phút khi sự cố), `Warm Standby` (môi trường dự phòng chạy thu gọn mở rộng trong vài phút) và `Multi-Site Active-Active` (downtime gần bằng 0 ở mức chi phí cao nhất)

* **Triển khai Kiến trúc Capstone Đầu-Cuối:**
  * Kết nối trọn vẹn kiến thức 11 tuần trước thành một ứng dụng Cloud hoàn chỉnh chuẩn production:
    * Dựng hạ tầng nền tảng Multi-AZ VPC 3 tầng, KMS CMK, Secrets Manager và cơ sở dữ liệu cô lập qua các lớp CloudFormation templates và Change Sets
    * Phân phối Frontend qua S3 riêng tư + CloudFront OAC và Backend qua lớp compute riêng (`ECS Fargate` sau Public ALB hoặc `API Gateway + Lambda`), tự động cập nhật bằng CodePipeline + CodeBuild
    * Tích hợp trọn bộ CloudWatch Dashboard, Alarms `5xx`/CPU gửi SNS, truy vết CloudTrail và AWS WAF bảo vệ lớp ứng dụng
  * Kiểm chứng phối hợp xuyên suốt giữa cô lập mạng, danh tính và định tuyến biên:
    * Xác nhận lớp compute riêng tư lấy thông tin DB động qua IAM Role và giao tiếp S3 nội bộ hoàn toàn qua S3 Gateway Endpoint

* **Đánh giá Thiết kế Well-Architected & Kiểm thử Toàn trình:**
  * Áp dụng quy trình đánh giá chuẩn trên AWS Well-Architected Tool:
    * Rà soát toàn diện hệ thống theo cả 6 trụ cột để phân loại High Risk Issues (HRIs) và Medium Risk Issues (MRIs) cùng lộ trình khắc phục ưu tiên
    * Ghi nhận rõ các đánh đổi kiến trúc giữa độ tin cậy Multi-AZ và chi phí phức tạp của Active-Active liên Region trong giới hạn ngân sách thực tập
  * Kiểm chứng đầy đủ tính đúng đắn chức năng, phòng vệ chiều sâu và khả năng giám sát thực tế:
    * Xác nhận người dùng chỉ truy cập được Frontend qua CloudFront HTTPS trong khi mọi truy cập trực tiếp S3 đều bị từ chối `403 AccessDenied`
    * Kiểm chứng WAF chặn các mẫu tấn công OWASP/vượt ngưỡng tần suất (`403 Forbidden`), DB subnets hoàn toàn không có đường ra internet trên Reachability Analyzer và CloudWatch ghi nhận đầy đủ log lẫn độ trễ
    * Lập bảng rà soát 6 trụ cột chỉ rõ các kiểm soát đạt chuẩn cùng cải tiến tiếp theo (như bổ sung Aurora Global Database hoặc Route 53 Failover khi cần SLA `RPO < 1 phút`)

* **Kỷ luật Thu hồi FinOps & Sẵn sàng Portfolio:**
  * Thực hiện dọn dẹp môi trường không lãng phí để bảo toàn ngân sách Free Tier / cá nhân:
    * Xóa các CloudFormation stacks ứng dụng, CI/CD, CSDL và mạng theo thứ tự phụ thuộc ngược bằng `aws cloudformation delete-stack`; thu hồi sạch ECR images, NAT Gateways, ALBs và Elastic IPs
    * Rà soát danh mục tài nguyên đa Region (`aws ec2 describe-addresses`, `aws rds describe-db-instances`, `aws ecs list-clusters`), AWS Cost Explorer và AWS Budgets để chắc chắn chi phí compute, NAT và RDS duy trì về mức `$0`
    * Đóng gói hoàn chỉnh sơ đồ kiến trúc Capstone, CloudFormation templates và nhật ký kiểm thử vào kho lưu trữ báo cáo thực tập

* **Điểm chính rút ra:**
  * Tổng hợp thành công lộ trình 12 tuần thực hành liên hoàn—từ nền tảng IAM/VPC đến Serverless, Container, IaC/CI/CD, Data Analytics/AI và Capstone chuẩn Well-Architected
  * Thấu hiểu rằng kỹ thuật AWS chuẩn production đòi hỏi tư duy đồng bộ giữa cô lập mạng, tự động hóa IaC, bảo mật mặc định, quan sát hệ thống và kỷ luật FinOps
  * Xây dựng được bộ tài sản kỹ thuật tái sử dụng gồm CloudFormation templates, pipeline CI/CD, mẫu lệnh AWS CLI và bảng kiểm đánh giá kiến trúc cho các dự án Cloud Solutions Architect thực tế
  * Khép lại lộ trình kỹ thuật thực tập FCAJ 12 tuần với bộ nhật ký đầy đủ, đồng nhất và có thể kiểm chứng xuyên suốt toàn bộ các mảng dịch vụ AWS cốt lõi
