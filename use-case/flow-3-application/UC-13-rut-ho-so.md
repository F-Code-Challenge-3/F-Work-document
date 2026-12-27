# UC-13: Rút hồ sơ

- **Story**: Là ứng viên, tôi muốn rút hồ sơ khi không còn quan tâm.
- **Actor**: Candidate · **Giai đoạn**: P1
- **Rules**: BR-019, BR-021, BR-024, BR-025, BR-026

## Điều kiện trước
- Hồ sơ đang `SUBMITTED`, `SCREENING`, `ASSESSMENT` hoặc `INTERVIEW`.

## Luồng chính
1. Ứng viên chọn "Rút hồ sơ", có thể ghi lý do.
2. Hệ thống hỏi xác nhận và nói rõ không hoàn tác được.
3. Hệ thống chuyển sang `WITHDRAWN`, hủy lịch phỏng vấn sắp tới và báo Recruiter.

## Luồng thay thế
- **ALT-1** — Hồ sơ đang `OFFERED`: thay nút rút bằng "Từ chối đề nghị" (UC-17).

## Luồng lỗi
- **EXC-1** — Recruiter vừa kết thúc hồ sơ cùng lúc: báo trạng thái đã thay đổi và tải lại.

## Tiêu chí nghiệm thu
- **AC-1** — Khi rút xong, thì Recruiter không chuyển bước được nữa.
- **AC-2** — Khi hồ sơ đã kết thúc, thì gọi API rút nhận `409`.
