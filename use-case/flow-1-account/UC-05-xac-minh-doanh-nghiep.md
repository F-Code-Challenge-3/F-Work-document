# UC-05: Mở vai trò Recruiter và xác minh doanh nghiệp

- **Story**: Là đại diện doanh nghiệp, tôi muốn được xác minh để đăng tin tuyển dụng.
- **Actor**: Candidate, Recruiter · **Giai đoạn**: P1
- **Rules**: BR-001, BR-009, BR-010, BR-011

## Điều kiện trước
- Đã đăng nhập, chưa đại diện doanh nghiệp nào.

## Luồng chính
1. Người dùng chọn "Dành cho nhà tuyển dụng".
2. Người dùng nhập tên doanh nghiệp, mã số thuế mô phỏng, địa chỉ, website, giới thiệu.
3. Hệ thống tạo doanh nghiệp trạng thái `PENDING` và thêm vai trò `RECRUITER` vào tài khoản.
4. Người dùng vào được trang Recruiter, tạo được tin nháp nhưng chưa gửi duyệt được.
5. Admin duyệt (UC-26). Người dùng nhận thông báo và gửi được tin.

## Luồng thay thế
- **ALT-1** — Bị từ chối: xem lý do, sửa và gửi lại.

## Luồng lỗi
- **EXC-1** — Mã số thuế đã được dùng: từ chối, báo tại ô mã số thuế.

## Tiêu chí nghiệm thu
- **AC-1** — Khi gửi xong, thì cùng một tài khoản có cả `CANDIDATE` và `RECRUITER`.
- **AC-2** — Khi doanh nghiệp chưa `APPROVED`, thì gửi tin đi duyệt bị từ chối.
