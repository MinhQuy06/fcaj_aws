---
title: "Event 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch "Buổi Talkshow về AI Agent"

## Thông Tin Sự Kiện

- **Thời gian:** 26 tháng 09 năm 2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, TP. Hồ Chí Minh (văn phòng AWS)
- **Vai trò:** Người tham dự (Thực tập sinh First Cloud AI Journey)

## Mục Đích Của Sự Kiện

- Cập nhật bức tranh chuyển dịch từ Chatbot hỏi-đáp thụ động sang các hệ thống **AI Agent** có khả năng tự suy luận và thực thi tác vụ.
- Làm rõ kiến trúc đứng sau một AI Agent, đặc biệt là cách kết hợp mô hình ngôn ngữ, bộ nhớ ngữ cảnh (Memory) và gọi công cụ (Tools/Function Calling).
- Minh họa lộ trình triển khai AI Agent trên các dịch vụ quản lý của AWS, trọng tâm là **Amazon Bedrock**, Knowledge Bases và AWS Lambda.
- Kết nối thực tập sinh FCAJ với đội ngũ mentor và chuyên gia để định hướng con đường Cloud & AI.

## Nội Dung Nổi Bật

### Từ Chatbot truyền thống đến AI Agent

- **Chatbot truyền thống (Phản hồi tĩnh):** Chạy theo luồng hỏi-đáp một chiều dựa trên prompt cố định; không tự lập kế hoạch hay tương tác trực tiếp với hệ thống bên ngoài.
- **AI Agent (Vòng lặp tự hành):** Vận hành theo chu trình *nhận mục tiêu → suy luận (Reasoning) → chia nhỏ bước → gọi API/công cụ thực thi → tự kiểm tra kết quả*, giúp hoàn thành trọn vẹn tác vụ nhiều bước.

### Kiến Trúc Cốt Lõi Của Một AI Agent

Phần chia sẻ bóc tách 4 khối kiến trúc gắn kết bên trong một AI Agent:

- **LLM Core (Trung tâm điều phối):** Đóng vai trò bộ não đánh giá ngữ cảnh và quyết định bước hành động tiếp theo thay vì chỉ sinh văn bản.
- **Planning (Lập kế hoạch):** Chuyển yêu cầu phức tạp thành chuỗi hành động rõ ràng bằng các kỹ thuật như *Chain-of-Thought* hoặc *ReAct*.
- **Memory (Bộ nhớ đa tầng):** Tách trí nhớ ngắn hạn cho phiên hội thoại khỏi kho tri thức dài hạn truy xuất qua Vector Database và RAG.
- **Tools (Bộ công cụ):** Là "đôi tay" giúp Agent gọi REST API, truy vấn cơ sở dữ liệu hoặc thực thi mã nguồn nghiệp vụ.

### Triển Khai AI Agent Trên Nền Tảng AWS

- **Amazon Bedrock & Agents for Amazon Bedrock:** Cho phép cấu hình nhanh Agent trên nền tảng quản lý, kết nối **Knowledge Bases** để tra cứu tài liệu và **AWS Lambda** để chạy các Action Groups.
- **Guardrails (Rào chắn an toàn):** Kiểm soát đầu vào và đầu ra ngay tại tầng dịch vụ nhằm giảm ảo giác (Hallucination) và ngăn lộ dữ liệu nhạy cảm.

## Những Gì Học Được

### Tư Duy Thiết Kế Hệ Thống AI

- **Đặt bài toán trước công nghệ (Problem-first):** Không ép mọi quy trình dùng AI Agent; các luồng nghiệp vụ ổn định nên chạy bằng workflow cố định để tiết kiệm chi phí và dễ kiểm soát.
- **Kiểm soát rủi ro với Human-in-the-loop:** Trước các thao tác nhạy cảm như sửa/xóa dữ liệu, hệ thống cần bước xác nhận từ con người trước khi Agent thực thi.

### Kiến Trúc Kỹ Thuật

- **Phối hợp RAG và Function Calling:** Phân biệt rõ *RAG* (bổ sung tri thức đúng) với *Function Calling* (trao quyền gọi hàm thực thi có kiểm soát), tránh nhồi dữ liệu thô vào prompt.
- **Phân rã theo Multi-Agent:** Chia bài toán lớn thành các Agent chuyên trách giúp nâng cao độ chính xác và thuận tiện bảo trì từng phần.

## Ứng Dụng Vào Công Việc

- **Thử nghiệm Bedrock cùng kiến trúc Serverless:** Gắn kết kiến thức Lambda, API Gateway và DynamoDB đang thực hành để thử nghiệm gọi API từ Amazon Bedrock cho các tác vụ tóm tắt hoặc phân loại dữ liệu tự động.
- **Giới hạn quyền IAM cho Tools của Agent:** Áp dụng nguyên tắc Least Privilege—mỗi hàm Lambda làm tool cho Agent chỉ nhận quyền đọc/ghi đúng bảng dữ liệu mục tiêu.
- **Chuẩn hóa Prompt và Guardrails:** Thiết kế prompt có cấu trúc rõ vai trò, định dạng đầu ra và quy tắc từ chối kết hợp Guardrails để tối ưu chi phí token.

## Trải Nghiệm Trong Event

Ngồi trực tiếp tại văn phòng AWS tầng 26 Bitexco cho tôi trải nghiệm rất khác khi tự đọc tài liệu: những khái niệm trừu tượng về AI Agent được đặt ngay vào bối cảnh vận hành thực tế của hệ thống đám mây.

### Học hỏi từ các diễn giả và mentor

- Cách diễn giả đi từ bức tranh tổng thể xuống các tình huống thực tế giúp tôi nhận ra ranh giới giữa giải pháp hiệu quả và "bẫy chi phí" khi đưa AI vào sản phẩm.
- Phần Q&A thẳng thắn về *tối ưu token* và *giới hạn tin cậy của Agent* cho thấy làm AI thực chiến cần kỷ luật kỹ thuật chặt chẽ như lập trình backend.

### Kết nối và giao lưu

- Tôi làm quen thêm nhiều bạn thực tập sinh FCAJ cùng đam mê Cloud & AI, trao đổi kinh nghiệm làm lab AWS và nhận gợi ý kết hợp kỹ năng Cloud với AI từ mentor.
- Không khí cởi mở cùng những phần quà kỷ niệm ý nghĩa khiến buổi mở đầu kỳ thực tập thêm đáng nhớ.

## Một Số Hình Ảnh Khi Tham Gia Sự Kiện

![Buổi Talkshow về AI Agent](/images/4-EventParticipated/4.1-Event1/event1-photo.jpg)

## Kết Luận

Điều giá trị nhất sau buổi talkshow không chỉ là mô hình 4 thành phần của AI Agent trên Amazon Bedrock, mà là tư duy thiết kế tỉnh táo: luôn xuất phát từ bài toán thật, giữ chặt ranh giới bảo mật và kiểm soát chi phí. Đây là động lực thiết thực để tôi kết hợp nền tảng AWS đang thực tập với hướng phát triển ứng dụng AI thực tế.
