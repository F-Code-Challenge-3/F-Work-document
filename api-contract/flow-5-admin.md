# API Flow 5: Quản trị

Khuôn response, lỗi chung, kiểu dữ liệu: [quy-uoc-chung.md](quy-uoc-chung.md). P1 có UC-26 và UC-27.

| API | Việc | UC |
|---|---|---|
| `GET /api/v1/admin/identity-verifications` | Danh sách yêu cầu eKYC | UC-26 |
| `GET /api/v1/admin/identity-verifications/{identityVerificationId}` | Chi tiết eKYC | UC-26 |
| `POST /api/v1/admin/identity-verifications/{identityVerificationId}/approve` | Duyệt | UC-26 |
| `POST /api/v1/admin/identity-verifications/{identityVerificationId}/reject` | Từ chối | UC-26 |
| `GET /api/v1/admin/companies` | Danh sách doanh nghiệp | UC-26 |
| `GET /api/v1/admin/companies/{companyId}` | Chi tiết doanh nghiệp | UC-26 |
| `POST /api/v1/admin/companies/{companyId}/approve` | Duyệt | UC-26 |
| `POST /api/v1/admin/companies/{companyId}/reject` | Từ chối | UC-26 |
| `GET /api/v1/admin/jobs` | Danh sách tin | UC-27 |
| `GET /api/v1/admin/jobs/{jobId}` | Chi tiết tin | UC-27 |
| `POST /api/v1/admin/jobs/{jobId}/approve` | Duyệt, đăng công khai | UC-27 |
| `POST /api/v1/admin/jobs/{jobId}/reject` | Từ chối | UC-27 |
| `POST /api/v1/admin/jobs/{jobId}/restore` | Khôi phục tin bị ẩn | UC-27 |

Admin không có API nào xem CV hay kết quả AI (BR-045).

## Giống nhau ở cả ba loại

- Danh sách nhận `status` và `page`, xếp gửi trước đứng trước. Bỏ `status` thì chỉ lấy việc đang chờ duyệt: `PENDING` với eKYC và doanh nghiệp, `PENDING_REVIEW` với tin.
- Duyệt không có body. Từ chối gửi `{ reason }`, **bắt buộc**, tối đa 500 ký tự.
- Duyệt, từ chối, khôi phục trả `null`. FE quay lại danh sách và tải lại.
- Yêu cầu không còn chờ duyệt, ví dụ Admin khác vừa xử lý, trả `INVALID_STATUS` (UC-26/EXC-1).
- Người gửi nhận thông báo. Quyền mới có hiệu lực ngay, không cần đăng nhập lại (UC-26/AC-1).

## UC-26: Duyệt eKYC và doanh nghiệp

`GET /api/v1/admin/identity-verifications?status=PENDING&page=1`

```json
{
  "items": [
    {
      "identityVerificationId": "...",
      "fullName": "Nguyễn Văn A",
      "email": "ungvien1@example.com",
      "status": "PENDING",
      "submittedAt": "2027-01-05T08:00:00Z"
    }
  ],
  "page": 1,
  "pageSize": 10,
  "totalItems": 1,
  "totalPages": 1
}
```

`GET /api/v1/admin/identity-verifications/{identityVerificationId}` trả các trường trên và thêm `documentNumber`, `rejectReason`:

```json
{
  "identityVerificationId": "...",
  "fullName": "Nguyễn Văn A",
  "email": "ungvien1@example.com",
  "status": "PENDING",
  "submittedAt": "2027-01-05T08:00:00Z",
  "documentNumber": "TEST-000123",
  "rejectReason": null
}
```

Số giấy tờ chỉ có ở chi tiết, không có ở danh sách, vì mỗi lần mở chi tiết được ghi nhật ký truy cập (BR-046). Ảnh minh họa là ảnh có sẵn trong FE.

`GET /api/v1/admin/companies?status=PENDING&page=1`

```json
{
  "items": [
    {
      "companyId": "...",
      "name": "Sao Mai Tech",
      "taxCode": "MST-0001",
      "status": "PENDING",
      "submittedAt": "2027-01-05T08:00:00Z"
    }
  ],
  "page": 1,
  "pageSize": 10,
  "totalItems": 1,
  "totalPages": 1
}
```

`GET /api/v1/admin/companies/{companyId}` trả khuôn doanh nghiệp ở [UC-05](flow-1-account.md), thêm `ownerName` và `ownerEmail` của người đại diện.

## UC-27: Kiểm duyệt tin

`GET /api/v1/admin/jobs?status=PENDING_REVIEW&page=1`. `status` nhận mọi trạng thái của tin trừ `DRAFT`.

```json
{
  "items": [
    {
      "jobId": "...",
      "title": "Frontend Intern",
      "companyName": "Sao Mai Tech",
      "status": "PENDING_REVIEW",
      "deadline": "2027-01-31T16:59:59Z",
      "submittedAt": "2027-01-05T08:00:00Z"
    }
  ],
  "page": 1,
  "pageSize": 10,
  "totalItems": 1,
  "totalPages": 1
}
```

`GET /api/v1/admin/jobs/{jobId}` trả [khuôn chi tiết tin](flow-2-job.md) kèm phần thêm của Recruiter và Admin. Tin `DRAFT` trả `JOB_NOT_FOUND`.

- Duyệt: `PENDING_REVIEW` sang `PUBLISHED`, tin hiện công khai ngay.
- Từ chối: `PENDING_REVIEW` sang `REJECTED`.
- Khôi phục: `HIDDEN` sang `PUBLISHED`. P1 chưa có thao tác ẩn tin, nên làm API này cùng UC-28, UC-29 ở P2.

| HTTP | `errorCode` | Khi nào |
|---|---|---|
| 422 | `JOB_DEADLINE_PASSED` | Duyệt hoặc khôi phục tin đã quá hạn nộp (UC-27/EXC-1). Admin từ chối kèm lý do để Recruiter đổi hạn |
| 422 | `OWNER_ACCOUNT_LOCKED` | Duyệt hoặc khôi phục tin khi tài khoản chủ tin đang bị khóa (BR-006). Làm cùng UC-28 ở P2 |
