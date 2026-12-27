# UC-17: Đề nghị nhận việc và chốt kết quả

- **Story**: Là nhà tuyển dụng và ứng viên, chúng tôi muốn cùng xác nhận kết quả cuối.
- **Actor**: Recruiter, Candidate · **Giai đoạn**: P1
- **Rules**: BR-021, BR-023, BR-025, BR-026, BR-029

## Điều kiện trước
- Hồ sơ đang `INTERVIEW`.

## Luồng chính
1. Recruiter nhập mức lương, ngày bắt đầu, hạn phản hồi và lời nhắn, rồi gửi đề nghị.
2. Hồ sơ chuyển sang `OFFERED`, ứng viên nhận thông báo.
3. Ứng viên xem và bấm chấp nhận.
4. Hồ sơ chuyển sang `HIRED`, Recruiter nhận thông báo.

## Luồng thay thế
- **ALT-1** — Ứng viên từ chối: hồ sơ chuyển sang `NO_AGREEMENT`, có thể ghi lý do.
- **ALT-2** — Recruiter rút đề nghị khi ứng viên chưa trả lời: chuyển sang `NO_AGREEMENT`, bắt buộc có lý do.
- **ALT-3** — Quá hạn phản hồi: nhắc cả hai bên, không tự kết thúc hồ sơ.

## Luồng lỗi
- **EXC-1** — Hai bên thao tác cùng lúc: chỉ thao tác đầu tiên có hiệu lực, bên kia thấy trạng thái mới.

## Tiêu chí nghiệm thu
- **AC-1** — Khi Recruiter gửi đề nghị mà ứng viên chưa chấp nhận, thì hồ sơ không thể là `HIRED`.
- **AC-2** — Khi Recruiter gọi API chấp nhận thay ứng viên, thì bị từ chối.
