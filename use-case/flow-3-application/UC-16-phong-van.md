# UC-16: Lên lịch và ghi nhận phỏng vấn

- **Story**: Là nhà tuyển dụng, tôi muốn hẹn lịch và ghi nhận xét phỏng vấn.
- **Actor**: Recruiter, Candidate · **Giai đoạn**: P1
- **Rules**: BR-021, BR-022, BR-028, BR-029

## Điều kiện trước
- Hồ sơ đang `SCREENING`, `ASSESSMENT` hoặc `INTERVIEW`.

## Luồng chính
1. Recruiter nhập thời gian, hình thức, địa điểm hoặc link và ghi chú.
2. Hồ sơ chuyển sang `INTERVIEW` nếu chưa ở bước này, ứng viên nhận thông báo.
3. Ứng viên xác nhận tham gia.
4. Sau phỏng vấn, Recruiter ghi nhận xét nội bộ.
5. Recruiter gửi đề nghị (UC-17), hẹn vòng tiếp theo hoặc từ chối.

## Luồng thay thế
- **ALT-1** — Ứng viên xin đổi lịch kèm lý do: Recruiter đặt lịch mới, ứng viên xác nhận lại.

## Luồng lỗi
- **EXC-1** — Thời gian ở quá khứ: từ chối.

## Tiêu chí nghiệm thu
- **AC-1** — Khi đổi lịch, thì ứng viên nhận thông báo mới và phải xác nhận lại.
- **AC-2** — Ứng viên không thấy nhận xét nội bộ.
- **AC-3** — Giờ hiện đúng theo giờ Việt Nam.
