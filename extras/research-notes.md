# Research Notes — Trương Minh Phước

## 1. FastAPI Streaming vs WebSockets
- **WebSockets:** Phù hợp cho chat 2 chiều thực sự, nhưng overhead cao khi thiết lập kết nối (handshake).
- **SSE (Server-Sent Events) / StreamingResponse:** Phù hợp hơn cho việc LLM trả về token theo luồng. Đơn giản hóa backend vì dùng HTTP giao dịch thông thường.
- **Decision:** Sử dụng `FastAPI StreamingResponse` với generator function để yield token từ OpenAI stream.

## 2. SQLite for Session Management
- **Problem:** Làm sao để chatbot nhớ lịch sử hội thoại mà không làm chậm hệ thống?
- **Research:** Sử dụng SQLite local với SQLAlchemy. Mỗi session lưu một mảng JSON các message.
- **Optimization:** Chỉ load 5-10 message gần nhất để làm context cho LLM nhằm tiết kiệm token và giữ window size ổn định.

## 3. Ragas Framework Integration
- **Key Metrics:**
    - `Faithfulness`: Đảm bảo AI không bịa đặt (hallucination).
    - `Answer Relevance`: Đảm bảo câu trả lời bám sát câu hỏi user.
- **Workflow:** Sau mỗi câu trả lời, gửi bộ (Question, Context, Answer) qua module Ragas để đánh giá offline (async task).
