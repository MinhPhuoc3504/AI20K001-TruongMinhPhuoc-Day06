# Design Iterations — Trương Minh Phước

## v1: Basic Markdown Parser (Day 1)
- Dùng regex đơn giản để tìm heading trong file `.md`.
- Trả về toàn bộ nội dung heading đó cho LLM.
- **Vấn đề:** Bị quá tải context nếu bài FAQ dài.

## v2: Agent-based Routing (Day 2)
- Tách riêng `RouterAgent` và `QAAgent`.
- `RouterAgent` chỉ đọc danh sách đầu mục (structure) để chọn file/hạng mục đúng.
- Giúp giảm đáng kể cost và tăng độ chính xác.

## v3: Streaming & Retry Logic (Final)
- Thêm cơ chế Streaming để user thấy AI đang "gõ" câu trả lời.
- Thêm `llm_retry.py` để tự động thử lại khi API OpenAI bị rate limit hoặc timeout.
- Cấu trúc thư mục được dọn dẹp từ `backend/` sang `app/` để chuẩn hóa FastAPI project.
