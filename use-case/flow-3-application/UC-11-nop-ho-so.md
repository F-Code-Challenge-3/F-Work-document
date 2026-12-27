# UC-11: Nộp hồ sơ ứng tuyển

- **Story**: Là ứng viên, tôi muốn nộp CV vào một tin để được xét tuyển.
- **Actor**: Candidate · **Giai đoạn**: P1
- **Rules**: BR-004, BR-007, BR-016, BR-019, BR-020, BR-029, BR-034, BR-038

## Điều kiện trước
- eKYC `APPROVED`, có ít nhất một CV, tin đang `PUBLISHED` và còn hạn.

## Luồng chính
1. Ứng viên bấm "Ứng tuyển", chọn CV, viết Cover Letter nếu muốn.
2. Hệ thống nói rõ AI sẽ xử lý dữ liệu nào và để làm gì. Ứng viên chọn đồng ý hoặc không.
3. Ứng viên xác nhận nộp.
4. Trong một transaction, hệ thống tạo hồ sơ `SUBMITTED`, giữ bản CV, ghi lịch sử, tạo thông báo cho Recruiter và tác vụ AI nếu ứng viên đồng ý.
5. Hệ thống báo nộp thành công ngay, không chờ AI.

## Luồng thay thế
- **ALT-1** — Không đồng ý dùng AI: vẫn nộp bình thường, không tạo tác vụ AI.
- **ALT-2** — Đã rút hồ sơ trước đó: được nộp lại, tạo hồ sơ mới.

## Luồng lỗi
- **EXC-1** — Chưa eKYC: giải thích và dẫn tới UC-04.
- **EXC-2** — Đã nộp tin này: dẫn tới hồ sơ hiện có.
- **EXC-3** — Tin thuộc doanh nghiệp của chính mình: từ chối.
- **EXC-4** — Tin vừa đóng: báo tin không còn nhận hồ sơ.

## Tiêu chí nghiệm thu
- **AC-1** — Khi nộp hợp lệ, thì hồ sơ là `SUBMITTED` và Recruiter nhận thông báo.
- **AC-2** — Khi bấm nộp hai lần liên tiếp, thì chỉ có một hồ sơ.
- **AC-3** — Khi LLM đang hỏng, thì vẫn nộp thành công.
- **AC-4** — Khi không đồng ý dùng AI, thì không có dữ liệu nào của hồ sơ được gửi tới LLM.
- **AC-5** — Khi ứng tuyển vào tin của chính mình, thì bị từ chối ở server.
