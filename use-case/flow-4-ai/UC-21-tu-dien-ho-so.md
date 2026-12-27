# UC-21: AI tự điền hồ sơ từ CV

- **Story**: Là ứng viên, tôi muốn điền hồ sơ nhanh từ CV có sẵn.
- **Actor**: Candidate · **Giai đoạn**: P2
- **Rules**: BR-034, BR-035, BR-036, BR-038, BR-039, BR-042

## Điều kiện trước
- Có CV đọc được chữ và đã đồng ý dùng AI.

## Luồng chính
1. Ứng viên chọn CV và bấm "Tự điền".
2. Server tự tách họ tên và liên hệ. LLM tách kỹ năng, học vấn, kinh nghiệm, dự án.
3. Hệ thống hiện bản nháp cạnh dữ liệu hiện tại, đánh dấu phần thay đổi.
4. Ứng viên sửa, chọn phần muốn dùng và bấm lưu.

## Luồng thay thế
- **ALT-1** — Không tìm thấy một mục: để trống, không đoán.

## Luồng lỗi
- **EXC-1** — AI lỗi: giữ nguyên hồ sơ, ứng viên điền tay được.

## Tiêu chí nghiệm thu
- **AC-1** — Khi chưa bấm lưu, thì hồ sơ không thay đổi.
- **AC-2** — Khi CV không ghi năm tốt nghiệp, thì ô đó để trống.
