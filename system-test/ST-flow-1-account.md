# ST — Flow 1: Tài khoản và xác minh

## ST-01-01 — Đăng ký thành công
- **Ưu tiên**: Cao · **Kiểm tra**: UC-01/AC-1
- **Điều kiện**: email chưa được dùng.
- **Bước**: 1. Mở trang đăng ký. 2. Nhập dữ liệu hợp lệ và gửi. 3. Đăng nhập.
- **Mong đợi**: vào được trang ứng viên, chưa có chức năng Recruiter.

## ST-01-02 — Email trùng, khác chữ hoa
- **Ưu tiên**: Cao · **Kiểm tra**: UC-01/AC-2, BR-001
- **Điều kiện**: đã có `a@example.com`.
- **Bước**: đăng ký bằng `A@Example.com`.
- **Mong đợi**: báo lỗi tại ô email, không có tài khoản mới.

## ST-01-03 — Cố tự cấp quyền Admin
- **Ưu tiên**: Cao · **Kiểm tra**: UC-01/AC-3, BR-002
- **Điều kiện**: gọi API đăng ký bằng Swagger hoặc Postman.
- **Bước**: thêm trường vai trò `ADMIN` vào request.
- **Mong đợi**: tài khoản tạo ra chỉ có `CANDIDATE`.

## ST-02-01 — Không lộ email có tồn tại hay không
- **Ưu tiên**: Vừa · **Kiểm tra**: UC-02/AC-2, BR-005
- **Bước**: 1. Đăng nhập email không tồn tại. 2. Đăng nhập email đúng, mật khẩu sai.
- **Mong đợi**: hai câu báo lỗi giống hệt nhau.

## ST-02-02 — Khóa đăng nhập sau 5 lần sai
- **Ưu tiên**: Vừa · **Kiểm tra**: BR-005
- **Bước**: 1. Nhập sai mật khẩu 5 lần. 2. Nhập đúng mật khẩu.
- **Mong đợi**: lần đúng vẫn bị từ chối, có báo thời gian chờ.

## ST-02-03 — Đăng xuất hủy phiên
- **Ưu tiên**: Cao · **Kiểm tra**: UC-02/AC-3
- **Bước**: 1. Đăng nhập. 2. Đăng xuất. 3. Bấm nút quay lại của trình duyệt và tải lại trang.
- **Mong đợi**: bị chuyển tới trang đăng nhập.

## ST-02-04 — Vào đúng trang theo vai trò
- **Ưu tiên**: Cao · **Kiểm tra**: UC-02/AC-1
- **Bước**: đăng nhập lần lượt bằng `ungvien1` và `admin`.
- **Mong đợi**: `ungvien1` vào trang ứng viên, `admin` vào trang quản trị.

## ST-03-01 — Lưu hồ sơ cá nhân
- **Ưu tiên**: Cao · **Kiểm tra**: UC-03/AC-1
- **Bước**: 1. Sửa kỹ năng và kinh nghiệm. 2. Lưu. 3. Tải lại trang.
- **Mong đợi**: dữ liệu mới vẫn còn.

## ST-03-02 — Không sửa được hồ sơ người khác
- **Ưu tiên**: Cao · **Kiểm tra**: UC-03/AC-2, BR-003
- **Điều kiện**: có token của `ungvien1`.
- **Bước**: gọi API lưu hồ sơ, thêm trường `accountId` của `ungvien2` vào request.
- **Mong đợi**: chỉ hồ sơ của `ungvien1` thay đổi, hồ sơ của `ungvien2` giữ nguyên.

## ST-04-01 — Gửi eKYC bằng dữ liệu mẫu
- **Ưu tiên**: Cao · **Kiểm tra**: UC-04/AC-1, UC-04/AC-3
- **Điều kiện**: đăng nhập `ungvien2`.
- **Bước**: 1. Mở eKYC. 2. Bấm "Dùng dữ liệu mẫu". 3. Gửi.
- **Mong đợi**: form không có ô tải ảnh giấy tờ, trạng thái chờ duyệt, Admin thấy yêu cầu.

## ST-04-02 — Chặn số giấy tờ không phải dữ liệu mẫu
- **Ưu tiên**: Cao · **Kiểm tra**: UC-04/AC-2, BR-008
- **Bước**: nhập `001234567890` và gửi.
- **Mong đợi**: bị từ chối, database không lưu số này.

## ST-05-01 — Mở vai trò Recruiter trên cùng tài khoản
- **Ưu tiên**: Cao · **Kiểm tra**: UC-05/AC-1, BR-001
- **Điều kiện**: đăng nhập `ungvien1`.
- **Bước**: gửi thông tin doanh nghiệp với mã số thuế chưa dùng.
- **Mong đợi**: tài khoản có hai vai trò, doanh nghiệp chờ duyệt.

## ST-05-02 — Chưa xác minh thì không gửi được tin
- **Ưu tiên**: Cao · **Kiểm tra**: UC-05/AC-2, BR-009
- **Điều kiện**: đăng nhập `tuyendung3`.
- **Bước**: 1. Tạo tin nháp. 2. Gửi duyệt.
- **Mong đợi**: lưu nháp được, gửi duyệt bị từ chối kèm giải thích.

## ST-05-03 — Mã số thuế đã được dùng
- **Ưu tiên**: Vừa · **Kiểm tra**: UC-05/EXC-1, BR-011
- **Điều kiện**: đăng nhập `ungvien1`.
- **Bước**: gửi thông tin doanh nghiệp với mã số thuế của doanh nghiệp B.
- **Mong đợi**: báo lỗi tại ô mã số thuế, tài khoản không có thêm vai trò `RECRUITER`.

## ST-06-01 — Chuyển vai trò không lẫn dữ liệu
- **Ưu tiên**: Cao · **Kiểm tra**: UC-06/AC-1, UC-06/AC-2, BR-004
- **Điều kiện**: đăng nhập `haivaitro`.
- **Bước**: chuyển từ Candidate sang Recruiter.
- **Mong đợi**: không phải đăng nhập lại, menu đổi, không thấy CV cá nhân.

## ST-06-02 — Candidate gọi API Recruiter
- **Ưu tiên**: Cao · **Kiểm tra**: UC-06/AC-3, BR-003
- **Điều kiện**: có token của `ungvien1`.
- **Bước**: gọi API tạo tin.
- **Mong đợi**: nhận `403`.
