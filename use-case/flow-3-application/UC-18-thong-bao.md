# UC-18: Nhận thông báo

- **Story**: Là người dùng, tôi muốn được báo khi có thay đổi liên quan tới mình.
- **Actor**: Người dùng · **Giai đoạn**: P1
- **Rules**: BR-029, BR-030

## Điều kiện trước
- Đã đăng nhập.

## Luồng chính
1. Có sự kiện: hồ sơ mới, đổi trạng thái, lịch phỏng vấn, kết quả xác minh, tin được duyệt, tác vụ AI xong.
2. Hệ thống lưu thông báo, sau đó đẩy qua SignalR.
3. Biểu tượng chuông tăng số chưa đọc.
4. Người dùng mở thông báo, hệ thống đánh dấu đã đọc và chuyển tới trang liên quan.

## Luồng thay thế
- **ALT-1** — Đang offline: thấy thông báo khi mở lại trang.
- **ALT-2** — Thông báo thuộc vai trò khác với vai trò đang dùng: giao diện chuyển vai trò trước khi mở trang.

## Luồng lỗi
- **EXC-1** — SignalR mất kết nối: tự kết nối lại và tải lại danh sách.

## Tiêu chí nghiệm thu
- **AC-1** — Khi offline lúc có sự kiện, thì đăng nhập lại vẫn thấy thông báo.
- **AC-2** — Người dùng chỉ nhận thông báo của chính mình.
- **AC-3** — Nội dung thông báo không chứa dữ liệu CV hoặc eKYC.
