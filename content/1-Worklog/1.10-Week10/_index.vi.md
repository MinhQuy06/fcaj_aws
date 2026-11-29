---
title: "Worklog Tuần 10"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Thay thế thao tác thủ công ClickOps dễ sai lệch bằng Infrastructure as Code (IaC) khai báo chuẩn hóa qua các template AWS CloudFormation YAML phân tầng.
* Làm chủ cấu trúc template CloudFormation, các hàm nội tại, chia sẻ Outputs liên stack, Change Sets, Drift Detection và bảo vệ `DeletionPolicy`.
* Đánh giá ưu nhược điểm giữa AWS CloudFormation thuần, AWS CDK (lập trình hướng đối tượng) và HashiCorp Terraform.
* Thiết kế pipeline CI/CD tự động trên AWS kết nối kho mã nguồn GitHub với AWS CodeBuild, CodeDeploy và CodePipeline.
* Triển khai và cập nhật CloudFormation stack an toàn qua Change Sets, đồng thời dựng CodePipeline tự động build và deploy lên S3/CloudFront hoặc ECS sau mỗi lần commit.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu nguyên lý Infrastructure as Code và cấu trúc template AWS CloudFormation: <br>&emsp; + Rủi ro sai lệch cấu hình từ ClickOps so với IaC quản lý phiên bản, review code và tái lập đồng nhất <br>&emsp; + Các khối CloudFormation: `AWSTemplateFormatVersion`, `Parameters`, `Mappings`, `Conditions`, `Resources`, `Outputs` <br>&emsp; + Hàm nội tại (`!Ref`, `!GetAtt`, `!Sub`, `!Join`, `!If`, `!ImportValue`) và phụ thuộc giữa các tài nguyên <br> - **Thực hành:** <br>&emsp; + Viết template CloudFormation YAML khởi tạo VPC (`10.2.0.0/16`), Public/Private Subnets, IGW và Route Tables <br>&emsp; + Tham số hóa môi trường (`dev`/`prod`) và dải CIDR kèm kiểm tra hợp lệ `AllowedValues` <br>&emsp; + Chạy `aws cloudformation validate-template` và triển khai Network stack xuất ra VPC/Subnet IDs | 30/11/2026 | 30/11/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu CloudFormation Change Sets, Drift Detection và an toàn vòng đời stack: <br>&emsp; + Xem trước các thay đổi hoặc thay thế tài nguyên qua Change Sets trước khi áp dụng thật <br>&emsp; + Phát hiện chỉnh sửa thủ công ngoài luồng trên Console bằng CloudFormation Drift Detection <br>&emsp; + Bảo vệ dữ liệu với `DeletionPolicy` (`Retain`, `Snapshot`, `Delete`) và Stack Termination Protection <br> - **Thực hành:** <br>&emsp; + Viết Compute stack nhập Outputs từ Network stack để tạo Security Group và EC2 tích hợp SSM Instance Profile <br>&emsp; + Sửa luật Security Group trong file YAML, tạo Change Set xem tác động rồi mới thực thi cập nhật <br>&emsp; + Thử sửa tag/rule thủ công trên Console, chạy Drift Detection để phát hiện sai lệch và đồng bộ lại theo template | 01/12/2026 | 01/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu so sánh AWS CDK với Terraform và kiến trúc AWS CodeBuild: <br>&emsp; + Đối chiếu CloudFormation (YAML/JSON gốc), AWS CDK (TypeScript/Python biên dịch ra CFN) và Terraform (HCL đa đám mây kèm remote state) <br>&emsp; + Môi trường build AWS CodeBuild, cache Docker và các pha `buildspec.yml` (`install`, `pre_build`, `build`, `post_build`) <br>&emsp; + Nạp bí mật an toàn trong `buildspec.yml` qua khối `env.secrets-manager` và `env.parameter-store` <br> - **Thực hành:** <br>&emsp; + Viết tệp `buildspec.yml` chạy kiểm tra/build mã nguồn web tĩnh hoặc đóng gói Docker image và xuất artifacts <br>&emsp; + Tạo dự án AWS CodeBuild gắn IAM Service Role tuân thủ Least Privilege <br>&emsp; + Kích hoạt chạy thử CodeBuild độc lập và theo dõi chi tiết từng pha build trên CloudWatch Logs | 02/12/2026 | 02/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu AWS CodeDeploy và điều phối đa giai đoạn trên AWS CodePipeline: <br>&emsp; + Chiến lược CodeDeploy (`In-Place` so với `Blue/Green` cho ECS/EC2), tệp `appspec.yml` và lifecycle hooks <br>&emsp; + Các giai đoạn CodePipeline (`Source`, `Build`, `Test`, `Manual Approval`, `Deploy`) và mã hóa S3 artifact bucket <br>&emsp; + Kết nối GitHub qua AWS CodeConnections để kích hoạt webhook tự động mỗi khi có commit mới <br> - **Thực hành:** <br>&emsp; + Liên kết repository GitHub bằng AWS CodeConnections và tạo CodePipeline đa bước (`Source` -> `Build` -> `Deploy`) <br>&emsp; + Cấu hình bước Deploy đồng bộ tệp tĩnh lên S3 riêng tư kèm xóa cache CloudFront (hoặc cập nhật ECS Service) <br>&emsp; + Đẩy một commit mới lên nhánh `main` trên GitHub và kiểm chứng toàn bộ pipeline chạy tự động thành công | 03/12/2026 | 03/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu bảo mật pipeline IaC/CI/CD, cơ chế rollback và thu hồi stack chuẩn xác: <br>&emsp; + Quyền Least Privilege cho CI/CD runner, tự động rollback của CloudFormation và kiểm thử smoke test trước khi chuyển traffic <br>&emsp; + Tách stack lưu trạng thái dài hạn (VPC, KMS, RDS) khỏi stack ứng dụng thay đổi thường xuyên <br>&emsp; + Thứ tự xóa stack tuân thủ ràng buộc tham chiếu chéo `Export`/`!ImportValue` <br> - **Thực hành:** <br>&emsp; + Thử nghiệm một lỗi template/build có chủ đích để kiểm chứng CloudFormation tự rollback sạch sẽ và cảnh báo lỗi pipeline <br>&emsp; + Lưu lại kết quả chạy pipeline cùng các template YAML vào tài liệu báo cáo <br>&emsp; + Xóa theo đúng thứ tự: CodePipeline, CodeBuild, S3 artifact bucket, Compute stack rồi đến Network stack | 04/12/2026 | 04/12/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 10:

* **Infrastructure as Code với AWS CloudFormation:**
  * Xây dựng được bộ template khai báo hạ tầng có tham số hóa và tách tầng rõ ràng:
    * Tổ chức đầy đủ `AWSTemplateFormatVersion`, `Parameters` (ràng buộc `AllowedValues`), `Mappings` (ánh xạ AMI theo Region), `Conditions` (`prod` so với `dev`), `Resources` và `Outputs` liên stack
    * Sử dụng thuần thục các hàm nội tại (`!Ref`, `!GetAtt`, `!Sub`, `!Join`, `!If`, `!ImportValue`) để liên kết động VPC (`10.2.0.0/16`), Subnet và Security Group giữa Network stack và Compute stack
    * Áp dụng cơ chế bảo vệ dữ liệu quan trọng bằng `DeletionPolicy: Retain` / `Snapshot`, Stack Policies chống thay thế nhầm và Termination Protection
  * Thực thi quản trị thay đổi an toàn và kiểm soát sai lệch cấu hình:
    * Kiểm tra cú pháp bằng `aws cloudformation validate-template` và luôn tạo Change Sets (`aws cloudformation create-change-set`) để đánh giá tác động trước khi cập nhật stack
    * Vận hành Drift Detection sau khi giả lập chỉnh sửa tag/rule thủ công trên Console để phát hiện và đồng bộ về đúng trạng thái trong mã nguồn YAML

* **Đánh giá Hệ sinh thái IaC (CloudFormation vs. CDK vs. Terraform):**
  * Nắm rõ tiêu chí lựa chọn công cụ IaC theo kỹ năng đội ngũ, khả năng tái sử dụng và kiến trúc đa đám mây:
    * So sánh CloudFormation gốc (không cần quản lý file state ngoài, rollback trực tiếp tại control plane AWS), AWS CDK (construct L2/L3 hướng đối tượng bằng TypeScript/Python biên dịch ra CFN) và Terraform (ngôn ngữ HCL đa đám mây quản lý remote state trên S3)
    * Chuẩn hóa kiến trúc phân lớp tách hạ tầng lõi ít thay đổi (VPC/KMS/RDS) khỏi tầng ứng dụng phát hành liên tục
    * Đánh giá mô hình Nested Stacks so với chia sẻ liên stack qua `Export`/`!ImportValue` khi mở rộng hệ thống lớn

* **Tự động hóa CI/CD (CodeBuild, CodeDeploy, CodePipeline):**
  * Dựng pipeline phát hành phần mềm liên tục từ bước commit Git tới môi trường chạy thực tế:
    * Viết tệp `buildspec.yml` định nghĩa rõ các pha `install`, `pre_build`, `build`, `post_build` kèm truy xuất bí mật an toàn qua IAM (`env.secrets-manager` / `env.parameter-store`) và cache S3
    * Nắm vững chiến lược triển khai CodeDeploy (`Blue/Green` chuyển traffic không gián đoạn cho ECS/ALB qua hooks `BeforeAllowTraffic`/`AfterAllowTraffic` trong `appspec.yml` so với `In-Place`)
    * Kết nối GitHub qua AWS CodeConnections để tự động chạy CodePipeline (`Source` -> `CodeBuild` -> `Deploy`) khi có thay đổi trên `main`, đồng bộ tệp tĩnh lên S3 riêng tư kèm xóa cache CloudFront (hoặc cập nhật ECS)
    * Bảo vệ Artifact S3 Bucket của CodePipeline bằng mã hóa SSE-KMS và áp dụng cổng Manual Approval gửi SNS trước khi deploy lên production
    * Kiểm tra chi tiết log từng pha chạy CodeBuild trên CloudWatch Logs để chẩn đoán lỗi biên dịch nhanh chóng

* **An toàn Triển khai & Kỷ luật Thu hồi Hạ tầng:**
  * Đảm bảo hệ thống luôn sạch sẽ khi gặp sự cố build hoặc dọn dẹp môi trường:
    * Kiểm chứng tính nguyên tử của CloudFormation rollback khi triển khai lỗi, không để lại tài nguyên dở dang
    * Áp dụng IAM Role Least Privilege cho CI/CD runner, giới hạn CodeBuild và CodePipeline chỉ thao tác đúng S3 artifact bucket và stack mục tiêu
    * Thiết lập kiểm thử smoke test tự động trước khi chuyển lưu lượng người dùng sang phiên bản mới
  * Thực thi quy trình xóa bỏ đa stack chuẩn xác:
    * Xóa đúng thứ tự ngược (`CodePipeline` -> `CodeBuild` -> `Artifact S3` -> `Compute Stack` -> `Network Stack`) đảm bảo giải phóng khóa tham chiếu `Export`/`!ImportValue`
    * Lưu trữ lại bộ template CloudFormation YAML và tệp `buildspec.yml` đã kiểm chứng vào kho tài liệu

* **Điểm chính rút ra:**
  * Chấm dứt tình trạng cấu hình thủ công ClickOps thiếu nhất quán bằng việc mã hóa toàn bộ hạ tầng và quy trình triển khai trong Git
  * Thành thạo Change Sets, Drift Detection, `buildspec.yml` và CodePipeline giúp phát hành tính năng nhanh nhưng vẫn kiểm soát chặt rủi ro
  * Hiểu cách phân lớp IaC và tự động hóa CI/CD làm xương sống cho hệ thống phân tích dữ liệu, AI và dự án Capstone tổng kết
  * Chuẩn bị sẵn hạ tầng tự động hóa để triển khai Data Lake phi máy chủ và ứng dụng AI/GenAI trong tuần 11
