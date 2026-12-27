# UC-29: Báo cáo và xử lý vi phạm

- **Story**: Là người dùng, tôi muốn báo cáo tin xấu để Admin xử lý.
- **Actor**: Người dùng, Admin · **Giai đoạn**: P2
- **Rules**: BR-006, BR-017, BR-049, BR-050

## Điều kiện trước
- Đã đăng nhập, tin đang `PUBLISHED`.

## Luồng chính
1. Người dùng bấm "Báo cáo" trên tin, chọn lý do và mô tả thêm.
2. Hệ thống lưu báo cáo `PENDING`.
3. Admin mở danh sách, các báo cáo cùng một tin được gom lại.
4. Admin chọn bỏ qua, ẩn tin hoặc khóa tài khoản, và ghi lý do.
5. Hệ thống cập nhật báo cáo, báo người gửi và Recruiter nếu tin bị ẩn.

## Luồng thay thế
- **ALT-1** — Tin đã bị ẩn từ trước: Admin vẫn đóng được các báo cáo còn lại.

## Luồng lỗi
- **EXC-1** — Đã có báo cáo đang chờ cho tin này: từ chối, báo đã ghi nhận.

## Tiêu chí nghiệm thu
- **AC-1** — Khi có nhiều báo cáo, thì tin không tự bị ẩn.
- **AC-2** — Recruiter không thấy ai đã báo cáo.
