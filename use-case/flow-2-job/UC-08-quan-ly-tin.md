# UC-08: Quản lý tin của doanh nghiệp

- **Story**: Là nhà tuyển dụng, tôi muốn xem và đóng các tin của mình.
- **Actor**: Recruiter · **Giai đoạn**: P1
- **Rules**: BR-003, BR-015, BR-016

## Điều kiện trước
- Có vai trò `RECRUITER`.

## Luồng chính
1. Recruiter mở danh sách tin của doanh nghiệp, lọc theo trạng thái.
2. Mỗi tin hiện trạng thái, hạn nộp và số hồ sơ.
3. Recruiter chọn một tin để xem hồ sơ (UC-14) hoặc đóng tin.
4. Khi đóng, hệ thống hỏi xác nhận rồi chuyển tin sang `CLOSED`.

## Luồng thay thế
- **ALT-1** — Muốn sửa tin đã đăng: chọn "Tạo bản sao", hệ thống tạo tin nháp mới có cùng nội dung.
- **ALT-2** — Tin nháp hoặc bị từ chối: sửa trực tiếp.

## Luồng lỗi
- **EXC-1** — Mở tin của doanh nghiệp khác: trả `404`.

## Tiêu chí nghiệm thu
- **AC-1** — Khi đóng tin, thì ứng viên không nộp được nữa nhưng hồ sơ cũ vẫn xử lý được.
- **AC-2** — Khi gọi API sửa tin `PUBLISHED`, thì nhận `409`.
- **AC-3** — Khi quá hạn nộp, thì tin không nhận hồ sơ dù tác vụ tự đóng chưa kịp chạy.
