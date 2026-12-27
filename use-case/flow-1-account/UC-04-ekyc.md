# UC-04: Xác thực danh tính (eKYC mô phỏng)

- **Story**: Là ứng viên, tôi muốn xác thực danh tính để được nộp hồ sơ.
- **Actor**: Candidate · **Giai đoạn**: P1
- **Rules**: BR-007, BR-008, BR-010, BR-043, BR-045

## Điều kiện trước
- eKYC đang `NOT_SUBMITTED` hoặc `REJECTED`.

## Luồng chính
1. Ứng viên mở trang eKYC, thấy cảnh báo "Đây là mô phỏng, không nhập giấy tờ thật".
2. Ứng viên bấm "Dùng dữ liệu mẫu", hệ thống điền số giấy tờ dạng `TEST-…` và ảnh minh họa có sẵn.
3. Ứng viên gửi yêu cầu. Trạng thái chuyển sang `PENDING`.
4. Admin xử lý (UC-26). Ứng viên nhận thông báo kết quả.

## Luồng thay thế
- **ALT-1** — Bị từ chối: ứng viên xem lý do, sửa và gửi lại.

## Luồng lỗi
- **EXC-1** — Số giấy tờ không bắt đầu bằng `TEST-`: từ chối, không lưu dữ liệu đã nhập.
- **EXC-2** — Đang `PENDING` hoặc `APPROVED` mà gửi tiếp: từ chối.

## Tiêu chí nghiệm thu
- **AC-1** — Khi gửi dữ liệu mẫu, thì trạng thái là `PENDING` và Admin thấy yêu cầu.
- **AC-2** — Khi nhập số không có tiền tố `TEST-`, thì server từ chối và không lưu.
- **AC-3** — Form không có ô tải ảnh giấy tờ lên.
