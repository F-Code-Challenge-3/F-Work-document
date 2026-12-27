# UC-15: Giao và làm bài đánh giá

- **Story**: Là nhà tuyển dụng, tôi muốn giao bài đánh giá để hiểu thêm năng lực ứng viên.
- **Actor**: Recruiter, Candidate · **Giai đoạn**: P2
- **Rules**: BR-021, BR-027, BR-029

## Điều kiện trước
- Hồ sơ đang `SCREENING`.

## Luồng chính
1. Recruiter tạo bài gồm câu trắc nghiệm hoặc tự luận, đặt hạn nộp.
2. Hồ sơ chuyển sang `ASSESSMENT`, ứng viên nhận thông báo.
3. Ứng viên làm bài và nộp.
4. Hệ thống chấm phần trắc nghiệm, Recruiter chấm phần tự luận.
5. Recruiter quyết định bước tiếp theo.

## Luồng thay thế
- **ALT-1** — Quá hạn chưa nộp: báo Recruiter, Recruiter gia hạn hoặc chọn bước khác.

## Luồng lỗi
- **EXC-1** — Nộp lần hai hoặc nộp sau hạn: từ chối.

## Tiêu chí nghiệm thu
- **AC-1** — Khi quá hạn, thì hồ sơ không tự chuyển sang `REJECTED`.
- **AC-2** — Khi ứng viên tải đề bài, thì dữ liệu trả về không chứa đáp án đúng.
