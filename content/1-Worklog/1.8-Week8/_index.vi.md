---
title: "Worklog Tuần 8"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Hiểu bản chất containerization, cấu trúc phân lớp Docker image và tối ưu multi-stage Dockerfile nhằm giảm dung lượng và bề mặt tấn công.
* Quản trị kho container riêng tư với Amazon ECR kèm quét lỗ hổng bảo mật, khóa bất biến tag (immutable tags) và chính sách dọn dẹp vòng đời.
* Thiết kế điều phối container phi máy chủ trên Amazon ECS so sánh AWS Fargate với EC2 launch type và tách bạch rạch ròi vai trò IAM của Task.
* Thực hiện triển khai rolling không gián đoạn và Blue/Green trên ECS Fargate tích hợp Application Load Balancer (`ip` Target Group).
* Nắm vững tổng quan kiến trúc Amazon EKS gồm control plane Kubernetes được quản lý, chế độ node, mạng VPC CNI và bảo mật IRSA.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu nền tảng container và tối ưu Dockerfile chuẩn production: <br>&emsp; + Container (cgroups/namespaces dùng chung kernel host) so với Máy ảo VM (hypervisor + full OS) <br>&emsp; + Multi-stage Docker builds tách biệt công cụ biên dịch khỏi runtime image tối giản (slim/alpine) <br>&emsp; + Thực hành bảo mật image: `.dockerignore`, chạy bằng user không phải root (`USER`), gắn endpoint `/health` <br> - **Thực hành:** <br>&emsp; + Viết multi-stage `Dockerfile` cho một backend Node.js/Python nhẹ cung cấp `/health` và `/api/info` <br>&emsp; + Build và gắn tag `v1` trên máy (`docker build -t fcaj-api:v1 .`), đối chiếu kích thước image trước và sau tối ưu <br>&emsp; + Chạy container cục bộ, ánh xạ port và kiểm tra tiến trình chạy dưới non-root user (`whoami`) | 16/11/2026 | 16/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu Amazon Elastic Container Registry (ECR) và quét lỗ hổng bảo mật: <br>&emsp; + Private so với Public ECR repositories, tag immutability và mã hóa image bằng AWS KMS <br>&emsp; + Quét lỗ hổng tự động khi push (Scan on Push) tích hợp Amazon Inspector <br>&emsp; + ECR Lifecycle Policies tự động xóa image chưa gắn tag (untagged) và chỉ giữ N bản phát hành gần nhất <br> - **Thực hành:** <br>&emsp; + Tạo private ECR repository (`fcaj-api`) bật Scan on Push và tag immutability <br>&emsp; + Đăng nhập Docker CLI bằng token tạm thời từ `aws ecr get-login-password` truyền vào `docker login` <br>&emsp; + Đẩy `fcaj-api:v1` lên ECR, đọc kết quả quét lỗ hổng và gắn Lifecycle Policy tự xóa image untagged | 17/11/2026 | 17/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu kiến trúc Amazon ECS, AWS Fargate và phân tách vai trò IAM cho Task: <br>&emsp; + ECS Clusters, Task Definitions (tổ hợp vCPU/RAM, mạng `awsvpc` cấp ENI riêng, driver `awslogs`) <br>&emsp; + Phân biệt then chốt: `Task Execution Role` (agent kéo image ECR và đẩy CloudWatch Logs) so với `Task Role` (quyền AWS SDK của code) <br>&emsp; + AWS Fargate (phi máy chủ tính theo từng task) so với ECS trên EC2 (Cluster Capacity Providers) <br> - **Thực hành:** <br>&emsp; + Tạo tách biệt 2 IAM Role theo Least Privilege: `ecsTaskExecutionRole` và `fcajAppTaskRole` <br>&emsp; + Đăng ký ECS Task Definition (`FARGATE`, `0.25 vCPU`, `512 MB`) trỏ tới URI `v1` trên ECR và CloudWatch Log Group <br>&emsp; + Tạo Log Group `/ecs/fcaj-api`, chạy thử một standalone task và kiểm tra log container trên CloudWatch | 18/11/2026 | 18/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu ECS Services, tích hợp ALB `ip` Target Group và Auto Scaling: <br>&emsp; + Duy trì Desired Count của ECS Service phân bổ đều qua các Private Subnets đa AZ <br>&emsp; + ALB Target Group kiểu `ip` định tuyến thẳng tới ENI riêng của từng Fargate task trong chế độ `awsvpc` <br>&emsp; + Tham số Rolling Deployment không gián đoạn (`minimumHealthyPercent: 100`, `maximumPercent: 200`) so với Blue/Green CodeDeploy <br> - **Thực hành:** <br>&emsp; + Triển khai ALB trong Public Subnets trỏ tới Target Group kiểu `ip` kiểm tra đường dẫn `/health` <br>&emsp; + Khởi tạo ECS Fargate Service (`DesiredCount=2`) trong Private App Subnets kèm SG chaining (`sg-alb` -> `sg-ecs-task`) <br>&emsp; + Cấu hình ECS Service Auto Scaling (Target Tracking giữ `ECSServiceAverageCPUUtilization` ở `60%`) và kiểm thử truy cập HTTP | 19/11/2026 | 19/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu phát hành bản mới không gián đoạn và tổng quan kiến trúc Amazon EKS: <br>&emsp; + Thực hiện rolling update bất biến bằng cách đăng ký Task Definition revision `:2` và cập nhật Service <br>&emsp; + Kiến trúc Amazon EKS: control plane Multi-AZ do AWS quản lý, Managed Node Groups, EKS Fargate Profiles và EKS Auto Mode <br>&emsp; + Mạng Kubernetes trên AWS (VPC CNI cấp IP VPC cho pod) và IAM Roles for Service Accounts (IRSA / EKS Pod Identity) <br> - **Thực hành:** <br>&emsp; + Cập nhật phiên bản phản hồi của backend, build và push `fcaj-api:v2` lên ECR rồi tạo Task Definition revision `:2` <br>&emsp; + Cập nhật ECS Service kết hợp gửi request liên tục tới ALB để xác nhận không có gián đoạn khi chuyển đổi task <br>&emsp; + Giảm Desired Count về `0`, xóa ALB, ECS Service và dọn dẹp image ECR để tránh phát sinh chi phí Fargate | 20/11/2026 | 20/11/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 8:

* **Containerization & Quản trị Amazon ECR:**
  * Đóng gói container image chuẩn production với dung lượng gọn nhẹ và bề mặt tấn công tối thiểu:
    * Áp dụng multi-stage `Dockerfile` tách rời công cụ build khỏi runtime image tối giản, kết hợp `.dockerignore` và chạy tiến trình dưới `USER` non-root
    * Phân tích sự khác biệt về cơ chế cô lập kernel namespaces/cgroups của container so với ảo hóa phần cứng hypervisor của VM về tốc độ khởi động và mật độ tài nguyên
    * Thiết kế endpoint `/health` nhẹ giúp orchestrator kiểm tra trạng thái sống chính xác
  * Chuẩn hóa kho chứa image riêng tư trên Amazon ECR:
    * Bật Scan on Push (tích hợp Amazon Inspector) và tag immutability để ngăn chặn ghi đè ngoài ý muốn lên các tag đã phát hành (`v1`, `v2`)
    * Xác thực Docker CLI bằng token ngắn hạn từ `aws ecr get-login-password` truyền qua `docker login` và đọc báo cáo CVE bằng `aws ecr describe-image-scan-findings`
    * Gắn ECR Lifecycle Policy tự động xóa image chưa gắn tag (untagged) và giới hạn số lượng bản lưu trữ cũ

* **Kiến trúc Amazon ECS & AWS Fargate:**
  * Thành thạo các thành phần điều phối ECS và cơ chế chạy container phi máy chủ:
    * Thiết lập Task Definitions (`0.25 vCPU`, `512 MB`, lưu trữ tạm `20 GB` mặc định mở rộng tối đa `200 GB`) ở chế độ `awsvpc` cấp ENI, IP riêng và Security Group độc lập cho từng Fargate task
    * Đẩy luồng `stdout`/`stderr` của container về `/ecs/fcaj-api` qua driver `awslogs` của CloudWatch Logs kèm tiền tố stream rõ ràng
    * Tách bạch nghiêm ngặt quyền hạn giữa `Task Execution Role` (agent hạ tầng kéo image ECR và ghi log `awslogs`) và `Task Role` (quyền AWS SDK trong mã nguồn ứng dụng)
    * Đối chiếu AWS Fargate (không phải vá lỗi EC2, tính phí theo giây vCPU/RAM, cô lập từng task) với EC2 Launch Type (Cluster Capacity Providers, tối ưu mật độ Reserved/Spot hoặc cần GPU/kernel tùy biến)

* **Tích hợp ALB & Triển khai Không gián đoạn:**
  * Vận hành microservice chịu lỗi trên nhiều Private Subnets đa AZ:
    * Kết nối Public ALB tới Target Group kiểu `ip` định tuyến trực tiếp vào ENI của từng Fargate task thông qua Security Group chaining (`sg-alb` -> `sg-ecs-task`)
    * Cấu hình ECS Service Auto Scaling (`Min=2`, `Max=6`) theo chính sách Target Tracking giữ `ECSServiceAverageCPUUtilization` ở mức `60%`
    * Thực hiện nâng cấp rolling không gián đoạn từ `fcaj-api:v1` lên `fcaj-api:v2` với `minimumHealthyPercent=100` và `maximumPercent=200`, rút kết nối task cũ chỉ sau khi task mới vượt qua `/health` check
    * Nắm rõ quy trình Blue/Green ECS deployment qua AWS CodeDeploy kèm kiểm thử trên test listener (`8080`) của ALB trước khi chuyển traffic thật (`80`/`443`)
    * Giảm Desired Count về `0`, xóa ALB, Service và image ECR thử nghiệm sau khi kết thúc bài lab

* **Tổng quan Kiến trúc Amazon EKS:**
  * Nắm vững mô hình Kubernetes được quản lý trên AWS cho hệ thống cần tính tương thích đa đám mây:
    * Hiểu vai trò các thành phần EKS: Control Plane Multi-AZ (API Server/etcd) do AWS vận hành, Managed Node Groups, Fargate Profiles, EKS Auto Mode, AWS Load Balancer Controller và VPC CNI cấp IP VPC thật cho mỗi Pod
    * Áp dụng mô hình IRSA / EKS Pod Identity để cấp quyền IAM chi tiết tới từng Kubernetes ServiceAccount thay vì cấp rộng cho cả worker node
    * So sánh đánh đổi kiến trúc giữa ECS (đơn giản, tích hợp sâu AWS, ít chi phí vận hành) và EKS (hệ sinh thái Kubernetes, Helm/CRD phong phú)
  * Áp dụng tối ưu mạng container và quản trị chi phí vận hành:
    * Cân nhắc Fargate Spot cho các tác vụ nền chịu lỗi và điều chỉnh đúng vCPU/RAM dựa trên số liệu CloudWatch Container Insights

* **Điểm chính rút ra:**
  * Làm chủ trọn vẹn quy trình đóng gói microservice thành Docker image bất biến, lưu trữ an toàn trên Amazon ECR và vận hành phi máy chủ trên ECS Fargate
  * Hiểu rõ lý do phải tách riêng `Task Execution Role` với `Task Role` và dùng `ip` Target Group cho mạng `awsvpc`
  * Trực tiếp kiểm chứng quy trình rolling update không gián đoạn và tự co giãn ECS Service đứng sau ALB
  * Chuẩn bị sẵn các hệ thống serverless và container để tích hợp hệ thống giám sát, kiểm toán, mã hóa KMS, Secrets Manager và tường lửa AWS WAF trong tuần 9
