# ST — Flow 5: Quản trị

## ST-26-01 — Duyệt eKYC có hiệu lực ngay
- **Ưu tiên**: Cao · **Kiểm tra**: UC-26/AC-1
- **Điều kiện**: `ungvien2` đang đăng nhập, eKYC chờ duyệt.
- **Bước**: 1. Admin duyệt. 2. `ungvien2` nộp hồ sơ, không đăng nhập lại.
- **Mong đợi**: nộp được.

## ST-26-02 — Từ chối phải có lý do
- **Ưu tiên**: Cao · **Kiểm tra**: UC-26/AC-2, BR-010
- **Bước**: từ chối không nhập lý do, sau đó nhập lý do.
- **Mong đợi**: lần đầu không được, lần sau người gửi thấy lý do và gửi lại được.

## ST-26-03 — Người thường gọi API Admin
- **Ưu tiên**: Cao · **Kiểm tra**: UC-26/AC-3, BR-003
- **Bước**: dùng token `ungvien1` gọi API duyệt xác minh.
- **Mong đợi**: nhận `403`.

## ST-27-01 — Duyệt tin
- **Ưu tiên**: Cao · **Kiểm tra**: UC-27/AC-1, BR-014
- **Bước**: duyệt một tin, tìm tin ở trang công khai.
- **Mong đợi**: tin xuất hiện, Recruiter nhận thông báo.

## ST-28-01 — Khóa tài khoản đang đăng nhập
- **Ưu tiên**: Cao · **Kiểm tra**: UC-28/AC-1, BR-006
- **Điều kiện**: `tuyendung2` đang đăng nhập và có tin B1.
- **Bước**: 1. Admin khóa tài khoản. 2. `tuyendung2` thao tác tiếp.
- **Mong đợi**: thao tác bị từ chối, tin B1 không còn công khai.

## ST-28-02 — Admin không xem được CV
- **Ưu tiên**: Cao · **Kiểm tra**: UC-28/AC-2, BR-045
- **Bước**: dùng token Admin gọi API tải CV của `ungvien1`.
- **Mong đợi**: bị từ chối.

## ST-29-01 — Báo cáo và xử lý
- **Ưu tiên**: Cao · **Kiểm tra**: UC-29/AC-1, UC-29/AC-2, BR-049, BR-050
- **Bước**: 1. Hai ứng viên báo cáo tin B1, một người gửi hai lần. 2. Kiểm tra tin. 3. Admin ẩn tin.
- **Mong đợi**: lần gửi trùng bị từ chối; tin chỉ bị ẩn sau bước 3; Recruiter không thấy tên người báo cáo.
