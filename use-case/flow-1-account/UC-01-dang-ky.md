# UC-01: Đăng ký tài khoản

- **Story**: Là khách, tôi muốn tạo tài khoản bằng email để dùng các chức năng của F-Work.
- **Actor**: Khách · **Giai đoạn**: P1
- **Rules**: BR-001, BR-002, BR-005

## Điều kiện trước
- Chưa đăng nhập.

## Luồng chính
1. Khách mở trang đăng ký, nhập họ tên, email, mật khẩu và xác nhận mật khẩu.
2. Hệ thống kiểm tra dữ liệu và email chưa được dùng.
3. Hệ thống tạo tài khoản với vai trò `CANDIDATE`, mật khẩu lưu dạng băm.
4. Hệ thống chuyển tới trang đăng nhập và báo đăng ký thành công.

## Luồng thay thế
- **ALT-1** — Khách muốn tuyển dụng: đăng ký như bình thường, sau đó làm UC-05.

## Luồng lỗi
- **EXC-1** — Email đã tồn tại: báo lỗi tại ô email, gợi ý đăng nhập.
- **EXC-2** — Mật khẩu ngắn hoặc xác nhận không khớp: báo lỗi tại đúng ô, giữ lại dữ liệu khác.

## Tiêu chí nghiệm thu
- **AC-1** — Khi đăng ký hợp lệ, thì có một tài khoản mới với đúng một vai trò `CANDIDATE`.
- **AC-2** — Khi đăng ký `A@x.com` mà đã có `a@x.com`, thì hệ thống từ chối.
- **AC-3** — Khi request cố gửi thêm vai trò `ADMIN`, thì tài khoản vẫn chỉ là `CANDIDATE`.
