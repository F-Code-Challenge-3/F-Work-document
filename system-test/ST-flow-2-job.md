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
- **Điều kiện**: `ungvien1` đã nộp vào tin B1.
- **Bước**: 1. Đóng tin. 2. `ungvien3` thử nộp. 3. Recruiter chuyển bước hồ sơ cũ.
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

## ST-08-04 — Quá hạn thì không nhận hồ sơ, dù tin chưa tự đóng
- **Ưu tiên**: Cao · **Kiểm tra**: UC-08/AC-3, BR-016
- **Điều kiện**: tắt tác vụ quét định kỳ, tin B6 vẫn là `PUBLISHED`. Có token của `ungvien1`.
- **Bước**: gọi thẳng API nộp hồ sơ vào tin B6.
- **Mong đợi**: nhận `409`, không có hồ sơ mới.

## ST-09-01 — Kết hợp nhiều bộ lọc
- **Ưu tiên**: Cao · **Kiểm tra**: UC-09/AC-2
- **Bước**: lọc cùng lúc kỹ năng React, hình thức `REMOTE`, loại hình `INTERNSHIP`.
- **Mong đợi**: có tin B2, không có A1 và B1.

## ST-09-02 — Không lộ tin chưa công khai
- **Ưu tiên**: Cao · **Kiểm tra**: UC-09/AC-1, BR-014
- **Bước**: với tin B3 (nháp), B4 (chờ duyệt), B5 (bị ẩn), B6 (quá hạn): tìm kiếm và mở đường dẫn trực tiếp khi chưa đăng nhập.
- **Mong đợi**: không thấy trong kết quả, mở trực tiếp báo không khả dụng.

## ST-09-03 — Lọc lương vẫn giữ tin thỏa thuận
- **Ưu tiên**: Vừa · **Kiểm tra**: UC-09/AC-3, BR-013
- **Bước**: lọc mức lương từ 100 triệu.
- **Mong đợi**: tin B2 vẫn hiện và ghi "Thỏa thuận", không có A1 và B1.
