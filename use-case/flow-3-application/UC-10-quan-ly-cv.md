# UC-10: Tải lên và quản lý CV

- **Story**: Là ứng viên, tôi muốn lưu vài CV để chọn bản phù hợp khi ứng tuyển.
- **Actor**: Candidate · **Giai đoạn**: P1
- **Rules**: BR-018, BR-020, BR-043, BR-046, BR-047

## Điều kiện trước
- Có vai trò `CANDIDATE`.

## Luồng chính
1. Ứng viên chọn file PDF và đặt tên cho CV.
2. Server kiểm tra dung lượng, loại file thật và số CV hiện có.
3. Server lưu file vào nơi riêng tư với tên ngẫu nhiên, ghi thông tin vào database.
4. Server tách chữ từ PDF để dùng cho AI sau này. Bước này không gửi dữ liệu ra ngoài.
5. CV hiện trong danh sách. Ứng viên xem lại, đổi tên hoặc xóa được.

## Luồng thay thế
- **ALT-1** — PDF là ảnh scan: vẫn lưu, báo "AI không đọc được nội dung CV này".

## Luồng lỗi
- **EXC-1** — File không phải PDF hoặc quá 5 MB: từ chối, nói rõ giới hạn.
- **EXC-2** — Đã có 5 CV: yêu cầu xóa bớt.
- **EXC-3** — Lưu file thành công nhưng ghi database lỗi: xóa file vừa lưu, báo thử lại.

## Tiêu chí nghiệm thu
- **AC-1** — Khi đổi đuôi `.exe` thành `.pdf` rồi tải lên, thì server từ chối.
- **AC-2** — Khi người khác dùng link tải của CV, thì không tải được.
- **AC-3** — Khi xóa CV đã dùng để nộp hồ sơ, thì hồ sơ đó vẫn mở được bản CV đã nộp.
