# UC-22: AI hỗ trợ viết Cover Letter

- **Story**: Là ứng viên, tôi muốn có bản nháp Cover Letter hợp với tin để chỉnh lại.
- **Actor**: Candidate · **Giai đoạn**: P2
- **Rules**: BR-034, BR-035, BR-036, BR-038, BR-039, BR-042

## Điều kiện trước
- Có CV đọc được chữ, đã đồng ý dùng AI và đã chọn một tin.

## Luồng chính
1. Ứng viên chọn CV, tin, ngôn ngữ (Việt hoặc Anh) và ghi điều muốn nhấn mạnh.
2. Hệ thống tạo bản nháp, chỗ họ tên và liên hệ được server điền sau.
3. Ứng viên sửa và lưu, hoặc dùng luôn khi nộp hồ sơ (UC-11).

## Luồng thay thế
- **ALT-1** — Chưa ưng ý: tạo lại, bản đang sửa không bị mất nếu chưa xác nhận.

## Luồng lỗi
- **EXC-1** — AI lỗi: ứng viên vẫn tự viết được.

## Tiêu chí nghiệm thu
- **AC-1** — Bản nháp không nêu công ty, bằng cấp hoặc kỹ năng không có trong CV và ghi chú của ứng viên.
- **AC-2** — Hệ thống không tự nộp Cover Letter.
