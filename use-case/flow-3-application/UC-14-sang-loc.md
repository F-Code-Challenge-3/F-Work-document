# UC-14: Xem và sàng lọc hồ sơ

- **Story**: Là nhà tuyển dụng, tôi muốn xem hồ sơ và quyết định bước tiếp theo.
- **Actor**: Recruiter · **Giai đoạn**: P1
- **Rules**: BR-003, BR-021, BR-022, BR-031, BR-037, BR-044, BR-046

## Điều kiện trước
- Tin thuộc doanh nghiệp của Recruiter và có hồ sơ.

## Luồng chính
1. Recruiter mở danh sách hồ sơ của một tin, mặc định theo thời gian nộp, lọc theo trạng thái.
2. Recruiter mở một hồ sơ, xem CV, Cover Letter và kết quả AI nếu có (UC-19).
3. Recruiter bấm "Bắt đầu sàng lọc", hồ sơ chuyển sang `SCREENING`.
4. Recruiter ghi chú nội bộ nếu cần.
5. Recruiter chọn: giao bài đánh giá (UC-15), mời phỏng vấn (UC-16) hoặc từ chối.
6. Hệ thống ghi lịch sử và báo ứng viên.

## Luồng thay thế
- **ALT-1** — Chưa có kết quả AI, AI lỗi hoặc ứng viên không đồng ý: vẫn thao tác được mọi bước.
- **ALT-2** — Từ chối: bắt buộc chọn lý do, có cảnh báo ứng viên sẽ thấy lý do này.

## Luồng lỗi
- **EXC-1** — Ứng viên vừa rút hồ sơ: báo trạng thái đã thay đổi và tải lại.

## Tiêu chí nghiệm thu
- **AC-1** — Khi mở hồ sơ của doanh nghiệp khác, thì nhận `404`.
- **AC-2** — Khi từ chối mà không có lý do, thì không thực hiện được.
- **AC-3** — Danh sách không có điểm tổng AI và không sắp xếp theo AI.
- **AC-4** — Recruiter chỉ thấy nhãn "Đã xác thực", không thấy dữ liệu eKYC.
