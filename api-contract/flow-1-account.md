# API Flow 1: Tài khoản và xác minh

Khuôn response, lỗi chung, kiểu dữ liệu: [quy-uoc-chung.md](quy-uoc-chung.md).

| API | Việc | UC |
|---|---|---|
| `POST /api/v1/auth/register` | Đăng ký | UC-01 |
| `POST /api/v1/auth/login` | Đăng nhập | UC-02 |
| `POST /api/v1/auth/refresh` | Gia hạn phiên, lấy lại phiên khi tải lại trang | UC-02 |
| `POST /api/v1/auth/logout` | Đăng xuất | UC-02 |
| `GET /api/v1/candidate/profile` | Xem hồ sơ cá nhân | UC-03 |
| `PUT /api/v1/candidate/profile` | Lưu hồ sơ cá nhân | UC-03 |
| `GET /api/v1/candidate/identity-verification` | Xem trạng thái eKYC | UC-04 |
| `POST /api/v1/candidate/identity-verification` | Gửi eKYC | UC-04 |
| `POST /api/v1/candidate/company` | Đăng ký doanh nghiệp, mở vai trò Recruiter | UC-05 |
| `GET /api/v1/recruiter/company` | Xem doanh nghiệp của mình | UC-05 |
| `PUT /api/v1/recruiter/company` | Sửa và gửi lại sau khi bị từ chối | UC-05 |

## UC-01: Đăng ký

`POST /api/v1/auth/register`

| Trường | Bắt buộc | Quy tắc |
|---|---|---|
| `fullName` | có | Tối đa 100 ký tự |
| `email` | có | Đúng dạng email, tối đa 254 ký tự |
| `password` | có | 8 đến 100 ký tự |

- Trả `201`, `value` là `null`. FE chuyển tới trang đăng nhập và báo thành công.
- Ô "Xác nhận mật khẩu" chỉ FE kiểm tra, không gửi lên.
- BE luôn gán đúng một vai trò `CANDIDATE`. Request gửi thêm `role` hay `roles` thì bị bỏ qua (UC-01/AC-3).

| HTTP | `errorCode` | Khi nào |
|---|---|---|
| 409 | `EMAIL_ALREADY_USED` | Email đã có tài khoản, không phân biệt chữ hoa. Có `errors` cho ô `email` |

## UC-02: Đăng nhập và đăng xuất

| API | Gửi lên | `value` |
|---|---|---|
| `POST /api/v1/auth/login` | `{ email, password }` | Phiên |
| `POST /api/v1/auth/refresh` | Cookie refresh token | Phiên |
| `POST /api/v1/auth/logout` | Cookie refresh token | `null` |

Phiên:

```json
{
  "accessToken": "...",
  "account": {
    "accountId": "...",
    "fullName": "Nguyễn Văn A",
    "roles": ["CANDIDATE", "RECRUITER"]
  }
}
```

- `roles` chứa **tất cả** vai trò. Vai trò đang dùng do FE nhớ (UC-06).
- Đăng xuất khi phiên đã hết vẫn trả `200`.

| HTTP | `errorCode` | Khi nào |
|---|---|---|
| 401 | `INVALID_CREDENTIALS` | Sai email hoặc sai mật khẩu, không nói rõ cái nào sai |
| 401 | `SESSION_EXPIRED` | Refresh khi không có phiên, phiên hết hạn hoặc đã đăng xuất |
| 403 | `ACCOUNT_LOCKED` | Admin đã khóa tài khoản |
| 429 | `LOGIN_LOCKED` | Từ lần sai thứ 5 liên tiếp, phải chờ 15 phút. Nhập đúng trong lúc chờ vẫn bị từ chối |

## UC-03: Hồ sơ cá nhân

`GET /api/v1/candidate/profile`

```json
{
  "fullName": "Nguyễn Văn A",
  "email": "ungvien1@example.com",
  "phone": "0900000001",
  "about": "Sinh viên năm 3, muốn làm Frontend.",
  "skills": ["React", "JavaScript"],
  "educations": [
    {
      "school": "Đại học Ví Dụ",
      "major": "Kỹ thuật phần mềm",
      "startDate": "2024-09-01",
      "endDate": null
    }
  ],
  "experiences": [
    {
      "company": "Công ty Ví Dụ",
      "position": "Thực tập Frontend",
      "startDate": "2026-06-01",
      "endDate": "2026-08-31",
      "description": "Làm trang quản lý đơn hàng."
    }
  ],
  "projects": [
    {
      "name": "Quản lý thư viện",
      "description": "Web mượn sách, làm phần giao diện.",
      "link": "https://example.com/thu-vien"
    }
  ]
}
```

Chưa điền gì thì `phone`, `about` là `null` và các danh sách rỗng, không trả `404`.

`PUT /api/v1/candidate/profile`: gửi cùng khuôn, bỏ `email`. Trả hồ sơ mới nhất.

| Trường | Bắt buộc | Quy tắc |
|---|---|---|
| `fullName` | có | Tối đa 100 ký tự |
| `phone` | không | 10 hoặc 11 chữ số, bắt đầu bằng 0 |
| `about` | không | Tối đa 2000 ký tự |
| `skills` | có, được rỗng | Tối đa 30 mục, mỗi mục tối đa 50 ký tự |
| `educations`, `experiences`, `projects` | có, được rỗng | Mỗi danh sách tối đa 20 mục |

- Bắt buộc trong mỗi mục: học vấn cần `school`, `startDate`; kinh nghiệm cần `company`, `position`, `startDate`; dự án cần `name`. Ô ngắn tối đa 200 ký tự, `description` tối đa 2000.
- `endDate` là `null` nghĩa là "đến nay". `endDate` trước `startDate` thì lỗi nằm ở ô `experiences[0].endDate` (UC-03/EXC-1).
- API lấy tài khoản từ token, nên không có cách nào sửa hồ sơ của người khác (UC-03/AC-2).

## UC-04: eKYC mô phỏng

`GET /api/v1/candidate/identity-verification`

```json
{
  "status": "REJECTED",
  "documentNumber": "TEST-000123",
  "rejectReason": "Vui lòng bấm Dùng dữ liệu mẫu và gửi lại",
  "submittedAt": "2027-01-05T08:00:00Z"
}
```

- `status`: `NOT_SUBMITTED`, `PENDING`, `APPROVED`, `REJECTED`. Khi `NOT_SUBMITTED`, ba trường còn lại là `null`.
- `rejectReason` chỉ có khi `status` là `REJECTED`.

`POST /api/v1/candidate/identity-verification`: gửi lần đầu, hoặc gửi lại sau khi bị từ chối. Trả `201` với khuôn ở trên, `status` là `PENDING`.

| Trường | Bắt buộc | Quy tắc |
|---|---|---|
| `documentNumber` | có | Bắt đầu bằng `TEST-`, tối đa 30 ký tự |

- Nút "Dùng dữ liệu mẫu" do FE tự điền `TEST-` kèm 6 chữ số bất kỳ. Ảnh minh họa là ảnh có sẵn trong FE, không gửi lên (UC-04/AC-3).
- Số không có tiền tố `TEST-` trả `VALIDATION_FAILED`. BE không lưu và không ghi số đó vào log (BR-008).
- Gửi khi đang `PENDING` hoặc `APPROVED` trả `INVALID_STATUS`.

## UC-05: Mở vai trò Recruiter và xác minh doanh nghiệp

`POST /api/v1/candidate/company`

| Trường | Bắt buộc | Quy tắc |
|---|---|---|
| `name` | có | Tối đa 200 ký tự |
| `taxCode` | có | Mã số thuế mô phỏng, tối đa 20 ký tự |
| `address` | có | Tối đa 300 ký tự |
| `website` | không | Link, tối đa 300 ký tự |
| `description` | không | Tối đa 2000 ký tự |

Trả `201`:

```json
{
  "companyId": "...",
  "name": "Sao Mai Tech",
  "taxCode": "MST-0001",
  "address": "TP. Hồ Chí Minh",
  "website": "https://example.com",
  "description": "Công ty phần mềm 50 người.",
  "status": "PENDING",
  "rejectReason": null,
  "submittedAt": "2027-01-05T08:00:00Z"
}
```

- Trong một transaction, BE tạo doanh nghiệp `PENDING` và thêm vai trò `RECRUITER`.
- **Token đang giữ chưa có vai trò mới.** Thành công thì FE gọi ngay `POST /api/v1/auth/refresh` và dùng phiên mới, rồi mới mở trang Recruiter.

`GET /api/v1/recruiter/company` trả cùng khuôn. `status` là `PENDING`, `APPROVED` hoặc `REJECTED`.

`PUT /api/v1/recruiter/company` gửi cùng các trường như lúc tạo. Chỉ dùng khi đang `REJECTED`; lưu xong thì `status` về `PENDING`, không cần bước gửi riêng. Trạng thái khác trả `INVALID_STATUS`.

| HTTP | `errorCode` | Khi nào |
|---|---|---|
| 409 | `TAX_CODE_ALREADY_USED` | Mã số thuế đã có doanh nghiệp khác dùng. Có `errors` cho ô `taxCode` |
| 409 | `COMPANY_ALREADY_EXISTS` | Tài khoản đã đại diện một doanh nghiệp (BR-011). FE chuyển tới trang doanh nghiệp |

## UC-06: Chuyển vai trò

Không có API. FE đọc `roles` trong phiên, đổi menu và nhớ lựa chọn trong `localStorage`. BE không biết "vai trò đang chọn", chỉ kiểm tra tài khoản có vai trò mà API yêu cầu hay không: thiếu thì trả `ROLE_REQUIRED` (UC-06/AC-3).
