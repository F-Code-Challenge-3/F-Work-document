# UC-24: AI luyện phỏng vấn thử

- **Story**: Là ứng viên, tôi muốn luyện trả lời để tự tin hơn.
- **Actor**: Candidate · **Giai đoạn**: P2
- **Rules**: BR-034, BR-035, BR-036, BR-037, BR-038, BR-042

## Điều kiện trước
- Đã đồng ý dùng AI và chọn một tin hoặc một vị trí.

## Luồng chính
1. Hệ thống tạo 5 câu hỏi dựa trên tin và CV.
2. Ứng viên trả lời từng câu bằng chữ.
3. Sau mỗi câu, AI nêu điểm tốt, điểm thiếu và cách trả lời rõ hơn.
4. Cuối buổi, hệ thống tóm tắt điều cần luyện thêm.

## Luồng thay thế
- **ALT-1** — Thoát giữa chừng: các câu đã trả lời được giữ, vào lại làm tiếp.

## Luồng lỗi
- **EXC-1** — AI lỗi ở một câu: giữ câu trả lời, cho thử lại câu đó.

## Tiêu chí nghiệm thu
- **AC-1** — Recruiter không xem được nội dung luyện tập.
- **AC-2** — Màn hình ghi rõ đây là luyện tập, không ảnh hưởng hồ sơ ứng tuyển.
