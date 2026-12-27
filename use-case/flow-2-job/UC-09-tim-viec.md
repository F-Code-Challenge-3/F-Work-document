# UC-09: Tìm và xem tin

- **Story**: Là ứng viên, tôi muốn tìm việc phù hợp và hiểu rõ yêu cầu, mức lương trước khi nộp.
- **Actor**: Khách, Candidate · **Giai đoạn**: P1
- **Rules**: BR-012, BR-013, BR-014, BR-016

## Điều kiện trước
- Không cần đăng nhập.

## Luồng chính
1. Người dùng nhập từ khóa và chọn bộ lọc: kỹ năng, loại hình, hình thức, địa điểm, mức lương.
2. Hệ thống hiện danh sách tin `PUBLISHED` còn hạn, có phân trang, mới nhất trước.
3. Người dùng mở một tin để xem đầy đủ thông tin và doanh nghiệp.
4. Người dùng bấm "Ứng tuyển" (UC-11).

## Luồng thay thế
- **ALT-1** — Không có kết quả: gợi ý bỏ bớt bộ lọc.
- **ALT-2** — Khách bấm "Ứng tuyển": chuyển tới đăng nhập, xong quay lại đúng tin đó.

## Luồng lỗi
- **EXC-1** — Tin không tồn tại, bị ẩn hoặc chưa duyệt: hiện "Tin không còn khả dụng".

## Tiêu chí nghiệm thu
- **AC-1** — Khi tìm kiếm, thì không bao giờ thấy tin chưa duyệt, bị ẩn hoặc hết hạn.
- **AC-2** — Khi dùng nhiều bộ lọc, thì kết quả thỏa tất cả bộ lọc.
- **AC-3** — Khi lọc theo lương, thì tin "Thỏa thuận" vẫn hiện, ghi rõ là thỏa thuận.
