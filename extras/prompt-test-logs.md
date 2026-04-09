# Prompt Test Logs — Trương Minh Phước

## Test Case 1: Phân loại câu hỏi về an toàn
- **Input:** "Tôi vừa bị mất túi xách trên xe taxi, trong đó có điện thoại và ví."
- **Expected:** `file_key`: "user", `category`: "1. An toàn", `is_urgent`: true.
- **Result:** Pass. Hệ thống nhận diện từ khóa "mất túi xách", "ví" và đánh dấu khẩn cấp.

## Test Case 2: Phân loại câu hỏi về thanh toán
- **Input:** "Tại sao tôi bị trừ 50k dù đã hủy chuyến?"
- **Expected:** `file_key`: "user", `category`: "4. Thanh toán & hoá đơn/VAT".
- **Result:** Pass. Router nhận diện đúng module thanh toán.

## Test Case 3: Câu hỏi chung chung (Failure Mode Test)
- **Input:** "Ứng dụng bị lỗi rồi."
- **Expected:** Router yêu cầu cung cấp thêm thông tin hoặc dẫn vào mục "Lỗi ứng dụng".
- **Result:** Pass. AI hỏi lại: "Bạn gặp lỗi khi đăng nhập hay khi đang đặt chuyến?" (Sử dụng prompt mẫu trong Router Agent).

## Test Case 4: Ragas Metric Validation
- **Input:** "Làm thế nào để xuất hóa đơn VAT?"
- **Answer:** Trả lời theo các bước 1-2-3 (context từ FAQ).
- **Faithfulness Score:** 0.95 (Thông tin hoàn toàn trích xuất từ tài liệu XanhSM).
- **Answer Relevance:** 1.0 (Trả lời trực diện vào câu hỏi).
