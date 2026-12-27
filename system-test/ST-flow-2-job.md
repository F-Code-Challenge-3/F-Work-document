# ST — Flow 2: Tin tuyển dụng

## ST-07-01 — Tạo tin và gửi duyệt
- **Ưu tiên**: Cao · **Kiểm tra**: UC-07/AC-1, BR-014
- **Điều kiện**: đăng nhập `tuyendung2`.
- **Bước**: 1. Nhập đủ thông tin. 2. Gửi duyệt. 3. Tìm tin ở trang công khai.
- **Mong đợi**: tin chờ duyệt, chưa xuất hiện công khai.

## ST-07-02 — Kiểm tra mức lương
- **Ưu tiên**: Cao · **Kiểm tra**: UC-07/AC-2, BR-013
- **Bước**: gửi lần lượt: `min 20 triệu, max 10 triệu`; để trống lương; chọn "Thỏa thuận".
- **Mong đợi**: hai lần đầu báo lỗi, lần cuối gửi được.

## ST-07-03 — Địa điểm theo hình thức làm việc
- **Ưu tiên**: Vừa · **Kiểm tra**: UC-07/AC-3, BR-012
- **Bước**: bỏ trống địa điểm, gửi với `REMOTE` rồi với `ONSITE`.
- **Mong đợi**: `REMOTE` gửi được, `ONSITE` báo thiếu địa điểm.

## ST-08-01 — Đóng tin
- **Ưu tiên**: Cao · **Kiểm tra**: UC-08/AC-1, BR-016
- **Điều kiện**: tin B1 đã có một hồ sơ.
- **Bước**: 1. Đóng tin. 2. Ứng viên khác thử nộp. 3. Recruiter chuyển bước hồ sơ cũ.
- **Mong đợi**: không nộp mới được, hồ sơ cũ vẫn xử lý được.

## ST-08-02 — Không sửa được tin đã đăng
- **Ưu tiên**: Vừa · **Kiểm tra**: UC-08/AC-2, BR-015
- **Bước**: gọi API sửa tin `PUBLISHED`.
- **Mong đợi**: nhận `409`. Giao diện chỉ có nút "Tạo bản sao".

## ST-08-03 — Không xem được tin của doanh nghiệp khác
- **Ưu tiên**: Cao · **Kiểm tra**: BR-003
- **Điều kiện**: đăng nhập `tuyendung2`.
- **Bước**: mở trang quản lý của tin A1 bằng đường dẫn trực tiếp.
- **Mong đợi**: nhận `404`.

## ST-09-01 — Kết hợp nhiều bộ lọc
- **Ưu tiên**: Cao · **Kiểm tra**: UC-09/AC-2
- **Bước**: lọc theo kỹ năng, hình thức và loại hình cùng lúc.
- **Mong đợi**: mọi kết quả thỏa cả ba điều kiện.

## ST-09-02 — Không lộ tin chưa công khai
- **Ưu tiên**: Cao · **Kiểm tra**: UC-09/AC-1, BR-014
- **Bước**: với tin nháp, chờ duyệt, bị ẩn, quá hạn: tìm kiếm và mở đường dẫn trực tiếp khi chưa đăng nhập.
- **Mong đợi**: không thấy trong kết quả, mở trực tiếp báo không khả dụng.
