# AI Conversation Log (Mockup/Text-based)

**User (Phước):** Làm thế nào để triển khai streaming API trong FastAPI mà vẫn lưu được history vào database sau khi luồng kết thúc?

**AI (Claude):** Bạn có thể sử dụng `BackgroundTasks` trong FastAPI hoặc thực hiện việc lưu vào database ngay trong generator function sau khi loop kết thúc. Tuy nhiên, cách tốt nhất là wrap generator lại...

**User (Phước):** Tôi muốn tích hợp thêm Ragas để đánh giá độ chính xác, có nên chạy eval đồng bộ không?

**AI (Gemini):** Không nên, vì Ragas gọi LLM để đánh giá (LLM-as-a-judge), nó sẽ làm chậm phản hồi của user. Bạn hãy đẩy vào một hàng đợi hoặc chạy async sau khi response đã gửi đi.

---
*Ghi chú: Đây là tóm tắt các cuộc hội thoại quan trọng giúp định hình kiến trúc hệ thống.*
