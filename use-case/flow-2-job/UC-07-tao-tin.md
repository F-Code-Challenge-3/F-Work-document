# UC-07: Tạo tin và gửi duyệt

- **Story**: Là nhà tuyển dụng, tôi muốn đăng tin rõ ràng để tìm đúng ứng viên.
- **Actor**: Recruiter · **Giai đoạn**: P1
- **Rules**: BR-009, BR-012, BR-013, BR-014, BR-017

## Điều kiện trước
- Có vai trò `RECRUITER`.

## Luồng chính
1. Recruiter mở form tạo tin, nhập các thông tin theo BR-012.
2. Recruiter tách yêu cầu thành từng dòng, đánh dấu bắt buộc hoặc ưu tiên. AI dùng danh sách này để đối chiếu (UC-19).
3. Recruiter chọn lương theo tháng hoặc "Thỏa thuận".
4. Recruiter xem trước và gửi duyệt.
5. Hệ thống kiểm tra, chuyển tin sang `PENDING_REVIEW`.

## Luồng thay thế
- **ALT-1** — Chưa điền xong: lưu nháp, chỉ bắt buộc có tiêu đề.
- **ALT-2** — Tin bị từ chối: sửa theo lý do của Admin và gửi lại.

## Luồng lỗi
- **EXC-1** — Doanh nghiệp chưa được xác minh: không gửi duyệt được, có link tới trang xác minh.
- **EXC-2** — Thiếu thông tin hoặc lương sai: báo lỗi tại từng ô.

## Tiêu chí nghiệm thu
- **AC-1** — Khi gửi duyệt hợp lệ, thì tin là `PENDING_REVIEW` và chưa hiện công khai.
- **AC-2** — Khi lương tối thiểu lớn hơn tối đa, thì không gửi được.
- **AC-3** — Khi chọn `REMOTE`, thì không bắt buộc nhập địa điểm.
