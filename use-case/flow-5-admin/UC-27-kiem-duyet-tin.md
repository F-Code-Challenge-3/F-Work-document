# UC-27: Kiểm duyệt tin

- **Story**: Là quản trị viên, tôi muốn kiểm tra tin trước khi hiện công khai.
- **Actor**: Admin · **Giai đoạn**: P1
- **Rules**: BR-006, BR-012, BR-014, BR-017, BR-029

## Điều kiện trước
- Có tin `PENDING_REVIEW`.

## Luồng chính
1. Admin mở danh sách tin chờ duyệt, cũ nhất trước.
2. Admin xem nội dung tin và doanh nghiệp.
3. Admin duyệt, tin chuyển sang `PUBLISHED` và hiện công khai.
4. Recruiter nhận thông báo.

## Luồng thay thế
- **ALT-1** — Từ chối: bắt buộc nhập lý do, tin chuyển sang `REJECTED`.
- **ALT-2** — Khôi phục tin `HIDDEN` còn hạn: tin về `PUBLISHED`.

## Luồng lỗi
- **EXC-1** — Tin đã quá hạn nộp lúc duyệt: không duyệt được, yêu cầu Recruiter đổi hạn.
- **EXC-2** — Tài khoản chủ tin đang bị khóa: không duyệt và không khôi phục được (BR-006).

## Tiêu chí nghiệm thu
- **AC-1** — Khi duyệt xong, thì tin xuất hiện trong kết quả tìm kiếm.
- **AC-2** — Khi bị từ chối, thì Recruiter thấy lý do và gửi lại được.
