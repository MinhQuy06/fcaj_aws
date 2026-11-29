---
title: "Event 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

# Báo cáo tham dự sự kiện: “AWS FOR SOFTWARE & FINANCIAL SERVICES COMPANIES DAY”

- **Đơn vị tổ chức:** Amazon Web Services (AWS)
- **Thời gian:** Ngày 08 tháng 10 năm 2026
- **Địa điểm:** 88 Đồng Khởi, Sài Gòn, TP. Hồ Chí Minh
- **Vai trò:** Người tham dự (Thực tập sinh First Cloud AI Journey – AWS Vietnam)

---

## 1. Tổng quan sự kiện

Sự kiện **AWS FOR SOFTWARE & FINANCIAL SERVICES COMPANIES DAY** được tổ chức nhằm cập nhật bức tranh thực tiễn về việc đưa **Agentic AI** từ bản demo thử nghiệm lên môi trường production, xây dựng nền tảng dữ liệu đạt chuẩn cho AI và hiện đại hóa hạ tầng ở quy mô doanh nghiệp. Chương trình hướng đến các kỹ sư phần mềm, kiến trúc sư giải pháp, đội ngũ dữ liệu và cộng đồng công nghệ đang phát triển ứng dụng đám mây trong lĩnh vực phần mềm (ISV) và tài chính (FSI). Xuyên suốt ba phiên chia sẻ, trọng tâm lớn nhất là cách kết hợp **Amazon Bedrock AgentCore**, quản trị dữ liệu chuẩn **AI-ready** và công cụ di dời thế hệ mới để biến AI thành giá trị vận hành thật sự.

## 2. Diễn giả

- **Dzung Ha – Solutions Architecture (AWS):** Chuyên gia với 13 năm kinh nghiệm phát triển phần mềm; chia sẻ thực chiến về hành trình đưa Agentic AI vượt qua tỷ lệ thất bại lên đến 46% để vận hành ổn định trên production với Amazon Bedrock và AgentCore.
- **Bình Trần – Senior Solutions Architecture (AWS):** Chia sẻ góc nhìn sắc bén về vai trò sống còn của dữ liệu (*"AI không có data như súng mà không có đạn"*), 5 tiêu chuẩn dữ liệu AI-ready và bài học triển khai thực tế từ mô hình của Vanguard.
- **Taiki Dang – Solutions Architecture, Migration & Modernize | Security, AWS:** Mang đến lộ trình di dời hệ thống lên Cloud ở quy mô lớn bằng Agentic AI thông qua AWS Transform, trải nghiệm Kiro (*"migration as a conversation"*) và kiểm soát vận hành bằng Bedrock AgentCore.

## 3. Nội dung chính

### Session 1: From demo to deployment – Solving Agentic AI's toughest challenges (Dzung Ha)

- **Thách thức đưa AI lên production:** Có tới **46%** ứng dụng AI rơi vào quên lãng trên chặng đường từ ý tưởng đến production. Khi dùng framework phát triển Agent trên Amazon Bedrock (tự do lựa chọn nhiều Foundation Model hoặc tự build model nội bộ), đội ngũ kỹ sư không còn sa lầy vào dựng hạ tầng thủ công mà tập trung vào nghiệp vụ cốt lõi.
- **Observability, Chi phí và Tối ưu độ trễ:** Theo tinh thần *"Bạn không thể sửa những gì bạn không nhìn thấy"*, cần theo dõi sát AI Agent gọi tool nào, dùng skill nào (Bedrock AgentCore hỗ trợ tự động hóa phần việc thủ công này), kiểm soát chặt token và định tuyến traffic hợp lý qua các Region. Để khắc phục việc câu hỏi đầu tiên thường chậm gây nản lòng người dùng, giải pháp là phân tích ý định ngay từ câu đầu để chọn model phù hợp (tác vụ nhẹ dùng model nhỏ/nhanh, tác vụ phức tạp mới gọi model mạnh).
- **Data & Context Pipeline (Chống rác vào – rác ra):** Kết hợp RAG để bổ sung tri thức riêng thay vì chỉ dựa vào Foundation Model; với tài liệu dài gây tràn context, thay vì cắt máy móc hoặc lạm dụng AI gây tốn phí, có thể xử lý bằng code dựa trên mục lục để tách theo section hợp lý và luôn cập nhật dữ liệu mới nhất.
- **Reliability & Trust:** Cần cố định nền tảng dữ liệu trước tiên (*như dọn căn nhà bừa bộn trước khi thả robot vào*); Agent phải biết nói *"không biết"* thay vì tự bịa câu trả lời khiến doanh nghiệp ra quyết định sai. Phải kiểm thử lặp lại (test & re-test), đồng thời cô lập môi trường, xác thực và phân quyền chặt chẽ để người dùng này tuyệt đối không truy xuất nhầm dữ liệu của người dùng khác.

### Session 2: Building high-quality data products for AI agents (Bình Trần)

- **5 tiêu chuẩn dữ liệu sẵn sàng cho AI (AI-ready):** Với thông điệp *"AI không có data như súng mà không có đạn"*, dữ liệu muốn đưa vào Agent phải đạt đủ 5 yếu tố: **Trusted** (chính xác, sạch, kiểm tra kỹ), **Contextual** (đủ ngữ cảnh), **Traceable** (truy vết được luồng suy luận), **Governed** (tường minh phạm vi quyền hạn) và **Operational** (có thể hành động và hỗ trợ ra quyết định thực tế). Nếu thiếu dù chỉ một yếu tố—đặc biệt là tầng nền **Trusted**—AI sẽ *"sai một cách rất tự tin"*.
- **8 nguyên tắc xây dựng dữ liệu chuẩn từ case study Vanguard:** Quy định rõ người chịu trách nhiệm chất lượng dữ liệu/model; đảm bảo định danh và bảo mật; xử lý metadata chưa định danh; xây dựng Semantic Layer bám sát domain; chuẩn bị bộ mẫu chuẩn (Ground-truth examples); tự động hóa kiểm tra chất lượng dữ liệu; kiểm soát thay đổi (Change Control); và đánh giá liên tục (Continuous Evaluation).
- **4 trụ cột tóm lược khi triển khai:**
  - *Data Contracts & Quality:* Chỉ một sự thật (fact) sai có thể đầu độc toàn bộ tầng dữ liệu phía sau, nên cần định nghĩa rõ Data Contract để cả người và AI hiểu đúng nghĩa dữ liệu.
  - *Traceability & Governance:* Truy vết rõ ai hỏi, Agent nào xử lý, chọn nguồn dữ liệu nào và phiên bản nào.
  - *Context Layer:* Chọn lớp ngữ cảnh phù hợp từng domain, kết nối metadata nghiệp vụ với metadata kỹ thuật.
  - *From Searchable to Actionable:* Xây dựng dữ liệu một lần nhưng dùng hiệu quả cho mọi engine và Agent theo mô hình dữ liệu mở (Apache Iceberg Open API), đồng thời khai thác hệ sinh thái AWS Data MCP Server.

### Session 3: Migration at scale with agentic AI (Taiki Dang)

- **Bài toán di dời hạ tầng lên Cloud:** Chi phí tự đầu tư và dựng server vật lý rất đắt đỏ, thời gian chờ phần cứng có thể kéo dài từ nửa năm đến 2 năm. Tuy nhiên, phần lớn các dự án migration hiện nay lại bị chững lại sau khoảng 1 năm do phức tạp về kỹ thuật, tổ chức và thiếu hụt nhân lực/tài nguyên.
- **AWS Transform – Tự động hóa toàn chuỗi di dời:** Giới thiệu quy trình chuẩn hóa gồm **Assess** (đánh giá), **Plan** (lập kế hoạch), dựng **Landing Zone**, **Convert Network**, **Rehost** và **Containerize** giúp rút ngắn đáng kể thời gian chuyển đổi.
- **Kiro – "Migration as a conversation":** Ứng dụng Agentic AI giúp biến các thao tác migration phức tạp thành luồng hội thoại tự nhiên, trực quan và dễ kiểm soát cho đội ngũ kỹ sư.
- **Kết hợp Amazon Bedrock AgentCore:** Tạo lớp kiểm soát chặt chẽ, minh bạch và an toàn xuyên suốt quá trình Agentic AI hỗ trợ chuyển đổi hệ thống quy mô lớn.

## 4. Bài học rút ra

### Hiểu biết kỹ thuật

- Đưa AI từ demo lên production không chỉ nằm ở việc gọi API mô hình ngôn ngữ, mà quyết định thành bại bởi **Observability**, quản lý ngữ cảnh (RAG, chia section thông minh bằng code thay vì lạm dụng LLM), kiểm soát token/latency và ranh giới bảo mật giữa các người dùng.
- Chất lượng của AI Agent phụ thuộc trực tiếp vào **nền tảng dữ liệu (Trusted Data, Data Contract, Semantic Layer, Apache Iceberg)**; dữ liệu lỗi sẽ khiến Agent suy luận sai lệch một cách tự tin.
- Agentic AI còn mở rộng sang chính bài toán vận hành hạ tầng như **Migration at scale** thông qua AWS Transform, Kiro và Bedrock AgentCore.

### Phát triển nghề nghiệp

- Nhận thức rõ xu hướng kỹ sư Cloud/AI hiện đại không chỉ dừng ở việc dựng dịch vụ đơn lẻ mà cần hiểu sâu cả chuỗi: **Hạ tầng Cloud + Dữ liệu sạch + AI Agent + Bảo mật/Quản trị**.
- Có định hướng rõ ràng hơn để kết hợp kiến thức nền tảng AWS đang thực tập (IAM, VPC, S3, Serverless, Data Lake) với các dịch vụ AI thế hệ mới như Amazon Bedrock và AgentCore.

### Cách tiếp cận chuyên nghiệp / Tư duy làm việc

- **Ưu tiên nền móng trước tính năng:** Luôn kiểm chứng độ sạch của dữ liệu, thiết lập phân quyền/cô lập rõ ràng và đặt giới hạn an toàn trước khi tối ưu các lớp AI phức tạp phía trên.
- **Thẳng thắn về giới hạn và kiểm thử liên tục:** Hệ thống kỹ thuật đáng tin cậy phải biết từ chối khi thiếu dữ liệu thay vì "bịa" câu trả lời; mọi thay đổi cần có quy trình test, re-test và đánh giá liên tục (Continuous Evaluation).

## 5. Áp dụng vào công việc

### Ứng dụng ngay lập tức

- **Chuẩn hóa dữ liệu và phân quyền trong bài lab FCAJ:** Rà soát chặt chẽ IAM Role (Least Privilege), cô lập ranh giới truy cập dữ liệu giữa các người dùng và kiểm tra kỹ dữ liệu đầu vào trước khi đưa vào các luồng Serverless/AI.
- **Tối ưu xử lý tài liệu & chi phí khi thực hành Amazon Bedrock:** Áp dụng cách tách văn bản theo cấu trúc mục lục bằng code trong pipeline thay vì đẩy nguyên khối lớn vào prompt gây tràn context và đội chi phí token.
- **Thiết lập giám sát ngay từ đầu:** Bật CloudWatch Logs/Metrics để theo dõi latency, lỗi và chi phí gọi API trong quá trình xây dựng các mini-project thực tập.
- **Kiểm thử hồi quy đầy đủ:** Hình thành thói quen kiểm thử lại (test & re-test) mỗi khi thay đổi prompt, dữ liệu nguồn hoặc cấu hình hạ tầng.

### Phát triển dài hạn

- Nghiên cứu sâu **Amazon Bedrock AgentCore**, kiến trúc RAG kết hợp Vector Store và các **AWS Data MCP Server** để xây dựng các Agent vận hành an toàn, có khả năng truy vết đầy đủ.
- Tìm hiểu chuyên sâu về **Data Engineering hiện đại** (Data Contracts, Semantic Layer, Apache Iceberg trên S3 Data Lake) nhằm xây dựng nguồn dữ liệu dùng một lần cho nhiều công cụ phân tích và AI Agent.
- Thực hành các quy trình đánh giá và chuyển đổi hạ tầng doanh nghiệp (**Assess → Plan → Landing Zone → Containerize**) để sẵn sàng cho các bài toán Cloud Migration thực tế.
- Hướng tới năng lực toàn diện của một **Cloud / AI Solutions Architect** biết cân bằng giữa tốc độ đổi mới, độ tin cậy, bảo mật và chi phí.

## 6. Trải nghiệm sự kiện

### Học hỏi từ các chuyên gia thực tế

Được trực tiếp lắng nghe anh **Dzung Ha**, anh **Bình Trần** và anh **Taiki Dang** chia sẻ giúp mình thấy rõ khoảng cách thực tế giữa một bản demo chạy thử trên máy cá nhân với một hệ thống Agentic AI vận hành thật ở quy mô doanh nghiệp. Những con số như **46%** dự án AI không lên nổi production hay các bài học từ Vanguard khiến mình thay đổi hẳn cách nhìn về độ khó của khâu vận hành và dữ liệu.

### Hiểu biết về phát triển nghề nghiệp

Qua góc nhìn của các Solutions Architect tại AWS, mình nhận ra giá trị của một kỹ sư không chỉ nằm ở việc viết code nhanh hay dùng model mới nhất, mà ở khả năng kết nối bài toán kinh doanh với kiến trúc dữ liệu, bảo mật và kiểm soát chi phí bền vững.

### Kiến thức thực tế

Mình đặc biệt ấn tượng với những mẹo kỹ thuật rất "đời" nhưng cực kỳ hữu ích: định tuyến câu hỏi đầu tiên sang model phù hợp để giữ trải nghiệm latency mượt mà, dùng code tách theo mục lục để xử lý tràn context tiết kiệm chi phí, và thiết lập Data Contract rõ ràng để AI không "đoán mò".

### Cộng đồng chuyên môn

Không khí sự kiện rất cởi mở và giàu tinh thần học hỏi; mình có dịp trao đổi trực tiếp với các anh chị kỹ sư, mentor và nhiều bạn cùng định hướng Cloud & AI để lắng nghe thêm kinh nghiệm triển khai thực tế tại Việt Nam.

### Phát triển cá nhân

Buổi tham dự giúp mình rèn luyện tư duy phản biện kỹ thuật—biết đặt câu hỏi *"Dữ liệu đã đủ tin cậy chưa? Phạm vi quyền hạn của Agent nằm ở đâu? Chi phí và độ trễ có kiểm soát được không?"*—trước khi bắt tay vào xây dựng bất kỳ giải pháp AI nào.

## 7. Một số hình ảnh sự kiện

![AWS for Software & Financial Services Companies Day](/images/4-EventParticipated/4.2-Event2/event2-photo.jpg)

## 8. Kết luận

Sự kiện **AWS FOR SOFTWARE & FINANCIAL SERVICES COMPANIES DAY** mang lại cho mình giá trị lớn nhất ở tư duy đưa **Agentic AI** đi từ ý tưởng thử nghiệm ra hệ thống production thực thụ: muốn Agent vận hành đáng tin cậy thì phải đặt **nền tảng dữ liệu AI-ready**, khả năng **Observability/Traceability** và **ranh giới bảo mật** lên hàng đầu. Bên cạnh đó, việc tiếp cận các công cụ như **Amazon Bedrock AgentCore**, **Apache Iceberg**, **AWS Transform** và **Kiro** đã mở ra lộ trình học tập rõ ràng, thiết thực để mình áp dụng ngay vào kỳ thực tập FCAJ tại AWS Vietnam và phát triển sự nghiệp Cloud & AI lâu dài.
