# UC-06: Chuyển vai trò

- **Story**: Là người có hai vai trò, tôi muốn chuyển giữa Candidate và Recruiter mà không đăng nhập lại.
- **Actor**: Người có hai vai trò · **Giai đoạn**: P1
- **Rules**: BR-001, BR-003, BR-004

## Điều kiện trước
- Tài khoản có cả `CANDIDATE` và `RECRUITER`.

## Luồng chính
1. Người dùng mở menu tài khoản, chọn vai trò còn lại.
2. Giao diện đổi menu và trang chính theo vai trò, trên đầu trang hiện rõ vai trò đang dùng.
3. Vai trò vừa chọn được nhớ cho lần sau.

## Luồng thay thế
- **ALT-1** — Tài khoản chỉ có một vai trò: thay nút chuyển bằng "Trở thành nhà tuyển dụng" (UC-05).

## Luồng lỗi
- **EXC-1** — Mở đường dẫn của vai trò không có: hiện trang "Không có quyền truy cập".

## Tiêu chí nghiệm thu
- **AC-1** — Khi chuyển vai trò, thì không phải đăng nhập lại.
- **AC-2** — Khi ở màn hình Recruiter, thì không thấy CV cá nhân và hồ sơ ứng tuyển của chính mình.
- **AC-3** — Khi tài khoản không có `RECRUITER` gọi thẳng API của Recruiter, thì nhận `403`.
