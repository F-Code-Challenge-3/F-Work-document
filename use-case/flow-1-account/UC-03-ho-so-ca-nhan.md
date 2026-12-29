# UC-03: Quản lý hồ sơ cá nhân

- **Story**: Là ứng viên, tôi muốn lưu thông tin nghề nghiệp để dùng lại khi ứng tuyển.
- **Actor**: Candidate · **Giai đoạn**: P1
- **Rules**: BR-003, BR-035, BR-039

## Điều kiện trước
- Đã đăng nhập với vai trò `CANDIDATE`.

## Luồng chính
1. Ứng viên mở trang hồ sơ.
2. Ứng viên sửa: họ tên, số điện thoại, giới thiệu, kỹ năng, học vấn, kinh nghiệm, dự án.
3. Hệ thống kiểm tra và lưu.

## Luồng thay thế
- **ALT-1** — Muốn điền nhanh: dùng AI tự điền từ CV (UC-21).

## Luồng lỗi
- **EXC-1** — Dữ liệu sai (ngày kết thúc trước ngày bắt đầu): báo lỗi tại ô tương ứng, không lưu.

## Tiêu chí nghiệm thu
- **AC-1** — Khi lưu xong và tải lại trang, thì dữ liệu mới vẫn còn.
- **AC-2** — Khi request sửa hồ sơ gửi kèm ID của người khác, thì chỉ hồ sơ của chính người gọi thay đổi.
