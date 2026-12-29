# UC-25: Chatbot hướng dẫn (RAG)

- **Story**: Là người dùng, tôi muốn hỏi cách dùng F-Work và nhận câu trả lời đúng tài liệu.
- **Actor**: Tất cả · **Giai đoạn**: P2
- **Rules**: BR-034, BR-036, BR-038, BR-041, BR-042

## Điều kiện trước
- Tài liệu hướng dẫn đã được chia đoạn, tạo vector và lưu vào database.

## Luồng chính
1. Người dùng mở khung chat, thấy thông báo đang nói chuyện với AI và không nên nhập thông tin cá nhân.
2. Người dùng đặt câu hỏi.
3. Hệ thống tạo vector cho câu hỏi, tìm các đoạn tài liệu gần nhất.
4. Hệ thống gửi câu hỏi và các đoạn tìm được cho LLM, yêu cầu chỉ trả lời theo đó.
5. Người dùng thấy câu trả lời kèm tên tài liệu nguồn.

## Luồng thay thế
- **ALT-1** — Không có đoạn nào đủ liên quan: trả lời "Mình chưa có thông tin về việc này", không gọi LLM.

## Luồng lỗi
- **EXC-1** — LLM lỗi: báo thử lại sau và đưa link trang hướng dẫn.

## Tiêu chí nghiệm thu
- **AC-1** — Khi hỏi cách làm eKYC, thì trả lời đúng và có nguồn.
- **AC-2** — Khi hỏi điều ngoài tài liệu, thì nói chưa có thông tin.
- **AC-3** — Khi hỏi thông tin CV của người khác, thì không trả dữ liệu nào.
