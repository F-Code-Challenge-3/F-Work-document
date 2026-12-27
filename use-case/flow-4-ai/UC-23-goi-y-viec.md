# UC-23: AI gợi ý việc làm

- **Story**: Là ứng viên, tôi muốn thấy các tin hợp với kỹ năng của mình.
- **Actor**: Candidate · **Giai đoạn**: P2
- **Rules**: BR-014, BR-032, BR-034, BR-035, BR-037, BR-042

## Điều kiện trước
- Hồ sơ có kỹ năng, hoặc có CV đọc được chữ. Đã đồng ý dùng AI.

## Luồng chính
1. Ứng viên mở trang "Việc phù hợp".
2. Hệ thống tạo vector từ kỹ năng và kinh nghiệm, tìm các tin `PUBLISHED` gần nhất bằng `pgvector`.
3. Hệ thống hiện tối đa 10 tin kèm lý do, ví dụ "Trùng kỹ năng: React, SQL".
4. Ứng viên mở tin để xem hoặc ứng tuyển.

## Luồng thay thế
- **ALT-1** — Chưa đồng ý dùng AI: gợi ý bằng cách so trùng kỹ năng trong database.
- **ALT-2** — Hồ sơ còn trống: mời bổ sung kỹ năng.

## Luồng lỗi
- **EXC-1** — Dịch vụ tạo vector lỗi: dùng cách của ALT-1.

## Tiêu chí nghiệm thu
- **AC-1** — Không gợi ý tin đã đóng, tin đã nộp hoặc tin của chính doanh nghiệp mình.
- **AC-2** — Mỗi gợi ý có lý do kiểm tra được từ hồ sơ.
