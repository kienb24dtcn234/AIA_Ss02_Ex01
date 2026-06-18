# BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

## Đáp án: **Phương án C**

## Phân tích lý do Phương án C là tối ưu nhất

Phương án C áp dụng đúng **Quy tắc vàng phân công nhiệm vụ cho AI** (Lesson 3): mỗi công cụ được sử dụng đúng thế mạnh của nó, tối đa hóa năng suất và giảm thiểu Context Switching.

- **Viết tài liệu API Guide → Web Chat:** Tác vụ viết văn bản dài, cần lập luận và cấu trúc ngôn ngữ tự nhiên. Web Chat (ChatGPT/Claude) là LLM đa năng, có thế mạnh về biên soạn tài liệu và brainstorm ý tưởng — đây chính là vai trò "Chuyên gia tư vấn tổng thể" (Lesson 2).

- **Refactor lớp Book trên 4 file → Agentic Assistant:** Tác vụ liên quan đến nhiều tệp tin phụ thuộc lẫn nhau (Book.java, BookService.java, BookController.java, BookRepository.java). Agentic Assistant có phạm vi hiểu ngữ cảnh toàn bộ dự án (Workspace Context) thông qua cơ chế lập chỉ mục (Indexing), nên có thể tự động đọc, phân tích và cập nhật đồng bộ cấu trúc trên tất cả các file mà không gây mâu thuẫn.

- **Sửa lỗi cú pháp nhỏ → Inline Code Assistant:** Tác vụ sửa nhanh tại 1 dòng code cụ thể (thiếu dấu `;`, sai kiểu dữ liệu). Inline Assistant (Ctrl+K) xử lý ngay tại chỗ trong IDE chỉ trong vài giây, không cần chuyển tab — loại bỏ hoàn toàn Context Switching.

## Nhược điểm của Phương án A

Phương án A sử dụng Web Chat cho cả 3 tác vụ, gây ra hai vấn đề nghiêm trọng:

1. **Context Switching liên tục:** Lập trình viên phải Alt+Tab qua lại giữa IDE và trình duyệt, copy-paste thủ công nội dung 4 file Java vào khung chat rồi dán ngược lại. Quá trình này tốn thời gian, dễ dán nhầm vị trí và làm mất sự tập trung.

2. **Thiếu ngữ cảnh dự án:** Web Chat chỉ hiểu đoạn mã được copy-paste thủ công, không thấy được mối liên kết giữa 4 file Book. Khi refactor, AI có thể sinh code mâu thuẫn về tên biến, kiểu dữ liệu giữa các file vì thiếu Workspace Context.

## Nhược điểm của Phương án B

Phương án B sử dụng Inline Code Assistant cho cả 3 tác vụ, gây ra hai hạn chế:

1. **Không phù hợp viết tài liệu dài:** Inline Code Assistant được thiết kế để gợi ý code và sửa lỗi nhanh tại chỗ, không phải để biên soạn tài liệu văn bản dài nhiều trang. Cố ép nó viết API Guide sẽ cho kết quả kém chất lượng và thiếu cấu trúc.

2. **Phạm vi ngữ cảnh hạn chế:** Inline Assistant chỉ hiểu file đang mở hiện tại và vài file liên quan gần nhất, không có khả năng quét và lập chỉ mục toàn bộ dự án. Khi refactor 4 file phụ thuộc lẫn nhau, nó không đảm bảo tính đồng bộ và dễ sinh ra lỗi tương thích giữa các file.
