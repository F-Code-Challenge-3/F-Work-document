# UC-28: Quản lý tài khoản

- **Story**: Là quản trị viên, tôi muốn khóa hoặc mở khóa tài khoản vi phạm.
- **Actor**: Admin · **Giai đoạn**: P2
- **Rules**: BR-002, BR-006, BR-045

## Điều kiện trước
- Đã đăng nhập với vai trò `ADMIN`.

## Luồng chính
1. Admin tìm tài khoản theo email hoặc tên, lọc theo vai trò và trạng thái.
2. Admin mở chi tiết: vai trò, trạng thái xác minh, lịch sử khóa.
3. Admin khóa tài khoản và nhập lý do.
4. Hệ thống thu hồi phiên và ẩn các tin đang đăng của tài khoản.

## Luồng thay thế
- **ALT-1** — Mở khóa: tài khoản đăng nhập lại được. Tin bị ẩn phải được khôi phục riêng (UC-27).

## Luồng lỗi
- **EXC-1** — Khóa chính mình hoặc khóa Admin khác: từ chối.

## Tiêu chí nghiệm thu
- **AC-1** — Khi bị khóa lúc đang đăng nhập, thì request kế tiếp bị từ chối.
- **AC-2** — Trang chi tiết không cho xem CV của người dùng.
