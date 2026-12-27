# UC-02: Đăng nhập và đăng xuất

- **Story**: Là người dùng, tôi muốn đăng nhập để truy cập đúng chức năng của mình.
- **Actor**: Khách, người dùng · **Giai đoạn**: P1
- **Rules**: BR-003, BR-005, BR-006

## Điều kiện trước
- Đã có tài khoản.

## Luồng chính
1. Người dùng nhập email và mật khẩu.
2. Hệ thống kiểm tra thông tin và trạng thái tài khoản.
3. Hệ thống cấp phiên đăng nhập kèm danh sách vai trò.
4. Hệ thống mở trang chính: Admin vào trang quản trị, người khác vào trang của vai trò dùng gần nhất.
5. Khi bấm đăng xuất, phiên bị hủy và quay về trang chủ.

## Luồng thay thế
- **ALT-1** — Phiên ngắn hạn hết hạn nhưng phiên dài hạn còn hiệu lực: tự gia hạn, người dùng không phải đăng nhập lại.

## Luồng lỗi
- **EXC-1** — Sai email hoặc mật khẩu: báo chung "Email hoặc mật khẩu không đúng".
- **EXC-2** — Sai 5 lần liên tiếp: khóa đăng nhập 15 phút và báo thời gian chờ.
- **EXC-3** — Tài khoản bị khóa: báo liên hệ quản trị viên.

## Tiêu chí nghiệm thu
- **AC-1** — Khi nhập đúng, thì vào được trang phù hợp vai trò.
- **AC-2** — Khi sai email và khi sai mật khẩu, thì câu báo lỗi giống hệt nhau.
- **AC-3** — Khi đã đăng xuất, thì phiên cũ không gia hạn được nữa.
