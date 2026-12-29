# UC-20: AI góp ý và chấm điểm CV

- **Story**: Là ứng viên, tôi muốn biết CV mạnh yếu chỗ nào để cải thiện.
- **Actor**: Candidate · **Giai đoạn**: P2
- **Rules**: BR-032, BR-034, BR-035, BR-036, BR-037, BR-038, BR-040, BR-042, BR-047

## Điều kiện trước
- Có CV đọc được chữ và đã đồng ý dùng AI.

## Luồng chính
1. Ứng viên chọn CV và mức chấm: Cơ bản, Tiêu chuẩn hoặc Chuyên sâu.
2. Với mức Chuyên sâu, ứng viên chọn thêm một tin.
3. Hệ thống tạo tác vụ nền và hiện trạng thái.
4. Ứng viên xem điểm từng tiêu chí, lý do, đoạn trích và cách sửa.

## Luồng thay thế
- **ALT-1** — Đã chấm cùng CV, cùng mức, cùng tin: hiện kết quả cũ, có nút chấm lại.

## Luồng lỗi
- **EXC-1** — Hết lượt trong ngày: báo thời điểm dùng lại được.
- **EXC-2** — AI lỗi: báo lỗi, có nút thử lại, không tính vào lượt dùng.

## Tiêu chí nghiệm thu
- **AC-1** — Mỗi tiêu chí có điểm, lý do và ít nhất một gợi ý sửa khi chưa đạt tối đa.
- **AC-2** — Recruiter không xem được điểm này.
