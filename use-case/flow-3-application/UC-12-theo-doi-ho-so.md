# UC-12: Theo dõi hồ sơ

- **Story**: Là ứng viên, tôi muốn biết hồ sơ đang ở bước nào để chủ động chuẩn bị.
- **Actor**: Candidate · **Giai đoạn**: P1
- **Rules**: BR-003, BR-022, BR-026, BR-029

## Điều kiện trước
- Đã nộp ít nhất một hồ sơ.

## Luồng chính
1. Ứng viên mở danh sách hồ sơ, lọc đang xử lý hoặc đã kết thúc.
2. Ứng viên mở một hồ sơ, thấy trạng thái hiện tại, tiến trình kèm thời gian và việc cần làm tiếp.
3. Khi trạng thái đổi, trang tự cập nhật.

## Luồng thay thế
- **ALT-1** — Bị từ chối: hiện lý do Recruiter đã chọn.

## Luồng lỗi
- **EXC-1** — Mất kết nối realtime: tải lại trang vẫn thấy trạng thái mới nhất.

## Tiêu chí nghiệm thu
- **AC-1** — Khi Recruiter chuyển bước, thì ứng viên đang mở trang thấy thay đổi mà không tải lại.
- **AC-2** — Khi mở hồ sơ của người khác, thì nhận `404`.
- **AC-3** — Ứng viên không thấy ghi chú nội bộ của Recruiter.
