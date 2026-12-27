# ST — Flow 3: Ứng tuyển và tuyển chọn

## ST-10-01 — Tải CV hợp lệ
- **Ưu tiên**: Cao · **Kiểm tra**: UC-10, BR-018
- **Bước**: tải lên PDF 1 MB, mở xem lại.
- **Mong đợi**: CV trong danh sách và mở đúng nội dung.

## ST-10-02 — Chặn file giả PDF và file quá lớn
- **Ưu tiên**: Cao · **Kiểm tra**: UC-10/AC-1, BR-018
- **Bước**: tải lên file `.exe` đổi tên thành `.pdf`, rồi PDF 6 MB.
- **Mong đợi**: cả hai bị từ chối, báo rõ lý do.

## ST-10-03 — CV không mở được bằng link chia sẻ
- **Ưu tiên**: Cao · **Kiểm tra**: UC-10/AC-2, BR-043
- **Bước**: sao chép địa chỉ tải CV của `ungvien1`, mở ở cửa sổ ẩn danh và bằng `ungvien2`.
- **Mong đợi**: cả hai không tải được.

## ST-10-04 — Xóa CV đã nộp
- **Ưu tiên**: Vừa · **Kiểm tra**: UC-10/AC-3, BR-020
- **Bước**: 1. Nộp hồ sơ. 2. Xóa CV khỏi kho cá nhân. 3. Recruiter mở hồ sơ.
- **Mong đợi**: Recruiter vẫn xem được bản đã nộp.

## ST-11-01 — Nộp hồ sơ thành công
- **Ưu tiên**: Cao · **Kiểm tra**: UC-11/AC-1
- **Điều kiện**: `ungvien1`, tin B1.
- **Bước**: chọn CV, đồng ý dùng AI, nộp.
- **Mong đợi**: báo thành công ngay, `tuyendung2` nhận thông báo.

## ST-11-02 — Chưa eKYC thì không nộp được
- **Ưu tiên**: Cao · **Kiểm tra**: BR-007
- **Điều kiện**: `ungvien2`.
- **Bước**: bấm ứng tuyển, sau đó gọi thẳng API nộp hồ sơ.
- **Mong đợi**: cả hai bị từ chối, giao diện dẫn tới trang eKYC.

## ST-11-03 — Không ứng tuyển tin của mình
- **Ưu tiên**: Cao · **Kiểm tra**: UC-11/AC-5, BR-004
- **Điều kiện**: `haivaitro`, tin A1.
- **Bước**: gọi thẳng API nộp hồ sơ.
- **Mong đợi**: bị từ chối, không có hồ sơ mới.

## ST-11-04 — Bấm nộp hai lần
- **Ưu tiên**: Cao · **Kiểm tra**: UC-11/AC-2, BR-019
- **Bước**: gửi hai request nộp gần như cùng lúc.
- **Mong đợi**: chỉ có một hồ sơ và một thông báo.

## ST-11-05 — LLM hỏng vẫn nộp được
- **Ưu tiên**: Cao · **Kiểm tra**: UC-11/AC-3, BR-038
- **Điều kiện**: đặt API key LLM sai trong môi trường test.
- **Bước**: nộp hồ sơ, Recruiter mở hồ sơ và chuyển bước.
- **Mong đợi**: nộp và sàng lọc bình thường, phần AI báo lỗi.

## ST-11-06 — Không đồng ý dùng AI
- **Ưu tiên**: Cao · **Kiểm tra**: UC-11/AC-4, BR-034
- **Bước**: nộp hồ sơ và không chọn đồng ý dùng AI.
- **Mong đợi**: hồ sơ được nộp, không có tác vụ AI, Recruiter thấy "Hồ sơ không dùng AI".

## ST-12-01 — Trạng thái cập nhật trực tiếp
- **Ưu tiên**: Cao · **Kiểm tra**: UC-12/AC-1
- **Điều kiện**: ứng viên và Recruiter mở hai trình duyệt.
- **Bước**: Recruiter bấm bắt đầu sàng lọc.
- **Mong đợi**: màn hình ứng viên đổi trạng thái mà không cần tải lại.

## ST-12-02 — Không xem được hồ sơ người khác
- **Ưu tiên**: Cao · **Kiểm tra**: UC-12/AC-2, BR-003
- **Bước**: `ungvien2` mở đường dẫn hồ sơ của `ungvien1`.
- **Mong đợi**: nhận `404`.

## ST-13-01 — Rút hồ sơ
- **Ưu tiên**: Cao · **Kiểm tra**: UC-13/AC-1, BR-025
- **Bước**: 1. Ứng viên rút hồ sơ. 2. Recruiter thử mời phỏng vấn.
- **Mong đợi**: hồ sơ `WITHDRAWN`, thao tác của Recruiter bị từ chối.

## ST-14-01 — Từ chối phải có lý do
- **Ưu tiên**: Cao · **Kiểm tra**: UC-14/AC-2, BR-022
- **Bước**: từ chối không chọn lý do, sau đó chọn lý do.
- **Mong đợi**: lần đầu không được, lần sau được và ứng viên thấy lý do.

## ST-14-02 — Recruiter khác không xem được hồ sơ và CV
- **Ưu tiên**: Cao · **Kiểm tra**: UC-14/AC-1, BR-044
- **Điều kiện**: hồ sơ thuộc tin B1, đăng nhập `haivaitro`.
- **Bước**: mở hồ sơ và địa chỉ tải CV bằng đường dẫn trực tiếp.
- **Mong đợi**: cả hai nhận `404`.

## ST-14-03 — Không nhảy cóc trạng thái
- **Ưu tiên**: Cao · **Kiểm tra**: BR-021
- **Bước**: gọi API gửi đề nghị khi hồ sơ đang `SUBMITTED`.
- **Mong đợi**: nhận `409`, trạng thái giữ nguyên.

## ST-15-01 — Quá hạn bài đánh giá không tự loại
- **Ưu tiên**: Vừa · **Kiểm tra**: UC-15/AC-1, BR-027
- **Bước**: để bài đánh giá quá hạn.
- **Mong đợi**: hồ sơ vẫn `ASSESSMENT`, Recruiter gia hạn được.

## ST-15-02 — Không lộ đáp án
- **Ưu tiên**: Cao · **Kiểm tra**: UC-15/AC-2
- **Bước**: ứng viên mở bài, xem response trong tab Network của trình duyệt.
- **Mong đợi**: không có đáp án đúng trong dữ liệu.

## ST-16-01 — Đổi lịch phỏng vấn
- **Ưu tiên**: Vừa · **Kiểm tra**: UC-16/AC-1, BR-028
- **Bước**: 1. Hẹn lịch. 2. Ứng viên xác nhận. 3. Recruiter đổi giờ.
- **Mong đợi**: ứng viên có thông báo mới, lịch cần xác nhận lại.

## ST-17-01 — Nhận việc cần hai bên
- **Ưu tiên**: Cao · **Kiểm tra**: UC-17/AC-1, UC-17/AC-2, BR-023
- **Bước**: 1. Recruiter gửi đề nghị. 2. Recruiter thử gọi API chấp nhận. 3. Ứng viên chấp nhận.
- **Mong đợi**: bước 2 bị từ chối, sau bước 3 hồ sơ là `HIRED`.

## ST-17-02 — Không đạt thỏa thuận
- **Ưu tiên**: Cao · **Kiểm tra**: BR-023, BR-025
- **Bước**: ứng viên từ chối đề nghị, Recruiter thử gửi đề nghị mới.
- **Mong đợi**: hồ sơ `NO_AGREEMENT`, không gửi lại được.

## ST-18-01 — Không mất thông báo khi offline
- **Ưu tiên**: Cao · **Kiểm tra**: UC-18/AC-1, BR-029
- **Bước**: 1. Ứng viên đăng xuất. 2. Recruiter chuyển bước. 3. Ứng viên đăng nhập lại.
- **Mong đợi**: có thông báo chưa đọc, bấm vào mở đúng hồ sơ.
