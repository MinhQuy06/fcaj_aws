---
title: "Worklog Tuần 11"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

* Thiết kế Data Lake đa vùng trên Amazon S3 (`raw`, `processed`, `curated`) tối ưu bằng định dạng cột Parquet và phân vùng kiểu Hive.
* Tự động hóa khám phá lược đồ dữ liệu và luồng ETL phi máy chủ với AWS Glue Data Catalog, Crawlers và ETL Jobs.
* Thực thi truy vấn SQL phân tích tiết kiệm chi phí trực tiếp trên S3 bằng Amazon Athena và tìm hiểu trực quan hóa BI trên Amazon QuickSight.
* So sánh 3 tầng AI/ML của AWS: Pre-trained AI APIs (Rekognition, Textract, Comprehend, Translate), Generative AI trên Amazon Bedrock và ML tùy biến trên Amazon SageMaker.
* Xây dựng pipeline phân tích S3 + Glue + Athena và triển khai Serverless AI API (API Gateway + Lambda + Rekognition/Bedrock) lưu kết quả vào DynamoDB và S3.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc S3 Data Lake và tối ưu lưu trữ dạng cột: <br>&emsp; + Phân vùng dữ liệu: `raw/` (dữ liệu thô bất biến), `processed/` (Parquet đã làm sạch), `curated/` (dữ liệu tổng hợp nghiệp vụ) <br>&emsp; + So sánh định dạng dòng CSV/JSON với định dạng cột Apache Parquet/ORC nén Snappy <br>&emsp; + Kỹ thuật cắt tỉa phân vùng (`year=2026/month=11/day=25/`) giúp giảm dung lượng quét và độ trễ <br> - **Thực hành:** <br>&emsp; + Tạo S3 Data Lake bucket với các prefix `raw/`, `processed/`, `curated/` và `athena-results/` <br>&emsp; + Upload tập dữ liệu mẫu CSV/JSON nhiều tháng vào các thư mục phân vùng trong `raw/` <br>&emsp; + Cấu hình S3 Lifecycle tự động chuyển dữ liệu `raw/` sau 90 ngày sang Glacier Instant Retrieval | 07/12/2026 | 07/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | - Tìm hiểu AWS Glue Data Catalog, Crawlers và khái niệm ETL phi máy chủ: <br>&emsp; + Glue Data Catalog Databases và Tables lưu siêu dữ liệu schema tách biệt hoàn toàn khỏi tệp S3 <br>&emsp; + Glue Crawlers tự động suy luận kiểu cột, phân vùng và classifier trên các prefix S3 <br>&emsp; + Glue ETL Jobs (PySpark `DynamicFrame`, job bookmarks đọc tăng dần) chuyển CSV/JSON sang Parquet <br> - **Thực hành:** <br>&emsp; + Tạo IAM Service Role cho AWS Glue tuân thủ Least Privilege giới hạn đúng bucket Data Lake <br>&emsp; + Khởi tạo Glue Database (`fcaj_analytics_db`) và chạy Glue Crawler quét `s3://<bucket>/raw/` <br>&emsp; + Kiểm tra cấu trúc bảng, cột phân vùng và thông số SerDe được sinh tự động trong Glue Data Catalog | 08/12/2026 | 08/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | - Tìm hiểu truy vấn SQL phi máy chủ Amazon Athena và trực quan hóa Amazon QuickSight: <br>&emsp; + Cơ chế tính giá engine Trino/Presto của Athena (`$5/TB` dữ liệu quét) và giới hạn Workgroup <br>&emsp; + Cắt giảm 80–95% chi phí quét bằng lệnh `CTAS` chuyển đổi sang Parquet nén Snappy có phân vùng <br>&emsp; + Bộ nhớ đệm SPICE của Amazon QuickSight kết nối Athena tạo dashboard tương tác nhanh <br> - **Thực hành:** <br>&emsp; + Cấu hình Athena Workgroup trỏ kết quả về `athena-results/` kèm trần cảnh báo `100 MB` mỗi truy vấn <br>&emsp; + Chạy truy vấn tổng hợp trên bảng CSV thô và ghi nhận dung lượng dữ liệu bị quét (KB/MB) <br>&emsp; + Thực thi `CTAS` (`CREATE TABLE AS SELECT`) xuất Parquet phân vùng vào `processed/`, chạy lại truy vấn và đối chiếu mức giảm chi phí | 09/12/2026 | 09/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | - Tìm hiểu hệ sinh thái AI/ML trên AWS: Pre-trained AI APIs, Amazon Bedrock và SageMaker: <br>&emsp; + Các dịch vụ AI dựng sẵn: Amazon Rekognition (thị giác), Textract (OCR/biểu mẫu), Comprehend (NLP) và Translate <br>&emsp; + Generative AI với Amazon Bedrock: Foundation Models phi máy chủ, Converse API, Knowledge Bases (RAG) và Guardrails <br>&emsp; + Tổng quan Amazon SageMaker cho bài toán ML chuyên sâu (Studio, huấn luyện phân tán, Model Registry, endpoints) <br> - **Thực hành:** <br>&emsp; + Đánh giá bài toán build-vs-buy giữa API dựng sẵn (Rekognition/Textract), Bedrock FM prompts và SageMaker <br>&emsp; + Kiểm thử gọi Amazon Rekognition (`detect-labels`) hoặc Amazon Bedrock (`converse` / `invoke-model`) qua CLI/SDK <br>&emsp; + Thiết kế cấu hình Bedrock Guardrails lọc thông tin nhạy cảm PII và kiểm soát phạm vi chủ đề trợ lý AI | 10/12/2026 | 10/12/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | - Tìm hiểu kiến trúc tích hợp Serverless AI và quản trị chi phí phân tích: <br>&emsp; + So sánh suy luận AI đồng bộ và bất đồng bộ qua API Gateway (giới hạn timeout `29s` so với hàng đợi SQS/Step Functions) <br>&emsp; + Lưu kết quả phân tích AI có cấu trúc trong DynamoDB và tệp nhị phân/tóm tắt trong S3 <br>&emsp; + Tránh lãng phí chi phí từ truy vấn Athena không phân vùng, dư thừa DPU Glue và SageMaker endpoint chạy nhàn rỗi <br> - **Thực hành:** <br>&emsp; + Triển khai Serverless AI endpoint (API Gateway + Lambda) gọi Amazon Rekognition hoặc Amazon Bedrock xử lý dữ liệu đầu vào <br>&emsp; + Lưu kết quả suy luận (nhãn/tóm tắt, độ tin cậy, timestamp) vào DynamoDB và payload vào S3 <br>&emsp; + Kiểm thử toàn trình bằng `curl`, sau đó xóa Glue Crawlers/Tables, Athena Workgroup, S3 Data Lake, API Gateway, Lambda và DynamoDB | 11/12/2026 | 11/12/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả đạt được tuần 11:

* **Data Lake Phi máy chủ & AWS Glue Data Catalog:**
  * Thiết kế mô hình S3 Data Lake phân tầng tách biệt dữ liệu gốc khỏi lớp dữ liệu tối ưu phân tích:
    * Quy hoạch các vùng lưu trữ `raw/` (dữ liệu CSV/JSON nguyên bản kèm quy tắc Lifecycle chuyển Glacier sau 90 ngày), `processed/` (Apache Parquet đã chuẩn hóa kiểu dữ liệu), `curated/` (bảng tổng hợp nghiệp vụ) và `athena-results/`
    * Tổ chức đường dẫn theo chuẩn Hive partitioning (`year=YYYY/month=MM/day=DD/`) cho phép bỏ qua các phân vùng không liên quan khi truy vấn
  * Tự động hóa lập chỉ mục siêu dữ liệu và luồng ETL với AWS Glue:
    * Khởi tạo database `fcaj_analytics_db` trong Glue Data Catalog và chạy Glue Crawler với IAM Role chỉ đọc đúng bucket Data Lake
    * Kiểm tra tên cột, kiểu dữ liệu, cấu hình SerDe và khóa phân vùng sinh tự động mà không cần dựng máy chủ cơ sở dữ liệu
    * Nắm vững thiết kế Glue ETL Jobs (PySpark `DynamicFrame` và Job Bookmarks đọc tăng dần) chuyển đổi dữ liệu thô sang Parquet

* **Phân tích Tối ưu Chi phí với Amazon Athena & QuickSight:**
  * Thực thi SQL trực tiếp trên S3 kèm cơ chế kiểm soát ngân sách chặt chẽ:
    * Cấu hình Athena Workgroup đặt giới hạn quét tối đa mỗi truy vấn (`100 MB`) và đường dẫn lưu kết quả tập trung tại `athena-results/`
    * Đối chiếu trực tiếp kết quả truy vấn CSV thô với bảng Parquet nén Snappy tạo bởi lệnh `CTAS` tại `processed/`, chứng minh mức sụt giảm mạnh dung lượng quét (`$5/TB` quét) nhờ đọc theo cột và cắt tỉa phân vùng
    * So sánh cập nhật phân vùng tự động qua Glue Crawler với lệnh `MSCK REPAIR TABLE` và Partition Projection cho dữ liệu chuỗi thời gian lớn
    * Nắm rõ cách Amazon QuickSight kết nối Athena và nạp dữ liệu vào bộ nhớ SPICE để phục vụ dashboard nhanh không tốn phí quét lặp lại

* **Dịch vụ AWS AI & Generative AI trên Amazon Bedrock:**
  * Phân tầng năng lực lựa chọn giải pháp AI/ML theo độ phức tạp bài toán và công sức kỹ thuật:
    * **Pre-trained AI APIs:** Amazon Rekognition (`DetectLabels`/`DetectText`), Textract (bóc tách bảng biểu tài liệu OCR), Comprehend (phân tích cảm xúc/thực thể NLP) và Translate
    * **Generative AI (Amazon Bedrock):** Gọi trực tiếp các Foundation Models phi máy chủ qua `Converse` API, xây dựng Knowledge Bases cho RAG tách đoạn tài liệu vào vector index và kiểm duyệt PII/chủ đề bằng Bedrock Guardrails
    * **Custom ML (Amazon SageMaker):** Nền tảng MLOps hoàn chỉnh (Studio, huấn luyện phân tán, Model Registry, endpoints) cho bài toán cần tự huấn luyện trọng số riêng
  * Áp dụng nguyên tắc lựa chọn build-vs-buy cho hệ thống AI/ML:
    * Ưu tiên API dựng sẵn và Bedrock Foundation Models trước khi đầu tư tự huấn luyện mô hình riêng trên SageMaker

* **Tích hợp Serverless AI API Thực tế:**
  * Xây dựng thành công microservice AI phi máy chủ từ đầu tới cuối:
    * Triển khai API Gateway + AWS Lambda (kèm IAM Role Least Privilege chỉ gọi Rekognition/Bedrock, ghi DynamoDB và S3)
    * Tiếp nhận dữ liệu đầu vào, lưu kết quả suy luận có cấu trúc (nhãn, điểm tin cậy, mã model hoặc văn bản tóm tắt kèm timestamp) vào DynamoDB cùng tệp liên quan trên S3
    * Phân biệt luồng gọi đồng bộ qua API Gateway (giới hạn timeout `29s`) với luồng bất đồng bộ qua SQS/Step Functions cho tài liệu lớn hoặc xử lý media hàng loạt
  * Kiểm soát chi phí phân tích dữ liệu và dịch vụ AI:
    * Phòng tránh truy vấn Athena quét toàn bộ bucket không phân vùng, cấp dư DPU cho Glue Job và quên tắt SageMaker endpoint nhàn rỗi
    * Thực hiện dọn dẹp sạch sẽ Glue Crawlers/Databases, Athena Workgroups, S3 Data Lake, Lambda, API Gateway và bảng DynamoDB thử nghiệm

* **Điểm chính rút ra:**
  * Hiểu cách bộ ba S3 + AWS Glue + Amazon Athena mang lại năng lực phân tích Data Lake trả tiền theo truy vấn mà không cần duy trì cụm kho dữ liệu chạy 24/7
  * Kiểm chứng thực tế sức mạnh của định dạng cột Apache Parquet và cắt tỉa phân vùng trong việc giảm chi phí Athena (`$5/TB` quét)
  * Làm chủ ma trận chọn công nghệ AI từ API dựng sẵn, Amazon Bedrock RAG/Guardrails đến SageMaker tùy biến
  * Hoàn thiện mảnh ghép dữ liệu và AI cuối cùng để bước vào thiết kế, triển khai, kiểm toán theo 6 trụ cột Well-Architected và tổng kết Capstone ở tuần 12
