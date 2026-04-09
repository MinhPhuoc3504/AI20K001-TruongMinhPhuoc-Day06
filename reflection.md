# Individual reflection — Trương Minh Phước (AI20K001)

## 1. Role
Backend Lead & RAG Architect. Phụ trách thiết kế kiến trúc hệ thống, luồng xử lý đa Agent (Router/QA) và tối ưu hóa kết nối Streaming API.

## 2. Đóng góp cụ thể
- **Kiến trúc Backend đa Agent:** Xây dựng cấu trúc modular với Router Agent để phân loại intent người dùng và QA Agent để trả lời dựa trên context, giúp hệ thống hoạt động ổn định và dễ mở rộng.
- **Streaming & Session Management:** Triển khai cơ chế streaming responses (FastAPI StreamingResponse) kết hợp với quản lý chat session trong SQLite/SQLAlchemy, mang lại trải nghiệm real-time mượt mà cho người dùng.
- **RAG Evaluation Integration:** Tích hợp bộ metric đánh giá (Ragas) vào quy trình xử lý của chatbot, cho phép theo dõi các chỉ số Faithfulness và Answer Relevance trực tiếp trên mỗi câu trả lời.

## 3. SPEC mạnh/yếu
- **Mạnh nhất: Failure Modes & Robustness.** Tôi đã dự đoán trước các tình huống user nhập nội dung nhạy cảm hoặc chung chung và thiết kế Router để bắt các ca này, đồng thời triển khai cơ chế Retry/Fallback khi gặp lỗi API LLM.
- **Yếu nhất: ROI Evaluation.** Phần tính toán ROI trong bản SPEC còn dừng lại ở mức giả định cơ bản, chưa có các metric kinh doanh chi tiết do phần lớn thời gian được dành cho việc hoàn thiện technical core.

## 4. Đóng góp khác
- Viết bộ script test API (`test_api.py`) và verification (`verify_backend.py`) để team có thể check nhanh trạng thái server sau mỗi commit.
- Hỗ trợ Tú (Frontend) debug luồng dữ liệu streaming và xử lý lỗi CORS giữa backend và UI.

## 5. Điều học được
Trước hackathon, tôi nghĩ RAG chỉ là nhúng (embedding) và tìm kiếm. Sau khi làm dự án thực tế với XanhSM, tôi nhận ra việc kết hợp giữa **Prompt-based Routing** và **Heuristic Scoring** trên file Markdown đôi khi hiệu quả và dễ kiểm soát hơn Vector DB trong phase prototype. Ngoài ra, việc hiểu sâu về streaming và retry logic giúp hệ thống mang tính production-ready hơn.

## 6. Nếu làm lại
Sẽ đầu tư thêm thời gian vào phần **Data Pre-processing**. Hiện tại việc parse markdown còn phụ thuộc nhiều vào cấu trúc file, nếu cấu trúc thay đổi sẽ dễ gãy. Nếu làm lại, tôi sẽ xây dựng một parser linh hoạt hơn hỗ trợ Metadata tagging cho từng heading để truy vấn chính xác hơn.

## 7. AI giúp gì / AI sai gì
- **Giúp:** Sử dụng Claude để thiết kế `implementation_plan.md` cho cơ chế Retry/Fallback cực kỳ chi tiết, tiết kiệm 2-3 tiếng research logic. Sử dụng Gemini để sinh các bộ test case cho Ragas dataset nhanh chóng.
- **Sai/mislead:** Khi hỏi về cách streaming qua FastAPI, AI lúc đầu gợi ý dùng WebSockets — một phương án quá phức tạp cho nhu cầu hiện tại của nhóm. Sau đó tôi phải tự chuyển hướng sang Server-Sent Events (SSE) đơn giản hơn. Bài học: AI cung cấp giải pháp kỹ thuật tốt nhưng thường "over-engineering".
