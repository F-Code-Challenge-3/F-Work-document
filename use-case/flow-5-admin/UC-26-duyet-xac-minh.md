# UC-26: Duyệt eKYC và doanh nghiệp

- **Story**: Là quản trị viên, tôi muốn duyệt yêu cầu xác minh để giữ nền tảng đáng tin.
- **Actor**: Admin · **Giai đoạn**: P1
- **Rules**: BR-002, BR-008, BR-010, BR-029, BR-045, BR-046

## Điều kiện trước
- Có yêu cầu `PENDING`.

## Luồng chính
1. Admin mở danh sách yêu cầu, chọn loại eKYC hoặc doanh nghiệp, cũ nhất trước.
2. Admin mở chi tiết, hệ thống ghi nhật ký truy cập.
3. Admin duyệt hoặc từ chối.
4. Hệ thống cập nhật trạng thái và báo người gửi.

## Luồng thay thế
- **ALT-1** — Từ chối: bắt buộc nhập lý do.

## Luồng lỗi
- **EXC-1** — Admin khác đã xử lý: báo yêu cầu đã được xử lý và tải lại.

## Tiêu chí nghiệm thu
- **AC-1** — Khi duyệt eKYC, thì ứng viên nộp hồ sơ được ngay, không cần đăng nhập lại.
- **AC-2** — Khi từ chối không có lý do, thì không thực hiện được.
- **AC-3** — Người không phải Admin gọi API này nhận `403`.
