# API: đăng nhập và danh sách tin

> **Bản nháp**, FE đang dùng dữ liệu giả theo khuôn này. Bảo và Thư duyệt trước khi code BE.

Phần dưới là nội dung của `value` trong khuôn response chung (xem `ARCHITECTURE.md` mục 5 trong repo `F-Work-be`).

## Phiên đăng nhập (UC-02)

| API | Gửi lên | `value` |
|---|---|---|
| `POST /api/v1/auth/login` | `{ email, password }` | Phiên |
| `POST /api/v1/auth/refresh` | Cookie refresh token | Phiên |
| `POST /api/v1/auth/logout` | Cookie refresh token | Không có |

Phiên:

```json
{
  "accessToken": "...",
  "account": { "accountId": "...", "fullName": "Nguyễn Văn A", "roles": ["CANDIDATE", "RECRUITER"] }
}
```

- Access token chỉ nằm trong bộ nhớ của FE. Refresh token nằm trong cookie `HttpOnly`, `Secure`, JavaScript không đọc được.
- FE và BE nên chạy cùng tên miền chính khi deploy. Khác tên miền thì một số trình duyệt chặn cookie này.

| HTTP | `errorCode` | Khi nào |
|---|---|---|
| 401 | `INVALID_CREDENTIALS` | Sai email hoặc mật khẩu |
| 401 | `SESSION_EXPIRED` | Không có phiên hoặc phiên đã hủy |
| 403 | `ACCOUNT_LOCKED` | Admin đã khóa tài khoản |
| 429 | `LOGIN_LOCKED` | Sai 5 lần, chờ 15 phút |

## Danh sách tin (UC-09)

`GET /api/v1/jobs`, không cần đăng nhập. Chỉ trả tin `PUBLISHED` còn hạn, mới nhất trước.

| Tham số | Ý nghĩa |
|---|---|
| `keyword` | Tìm trong tiêu đề và tên doanh nghiệp |
| `skill`, `location` | Tìm gần đúng |
| `employmentType` | `FULL_TIME`, `PART_TIME`, `INTERNSHIP` |
| `workMode` | `ONSITE`, `HYBRID`, `REMOTE`, `FLEXIBLE` |
| `minSalary` | VND. Giữ tin có `salaryMax >= minSalary` và mọi tin thỏa thuận |
| `page` | Bắt đầu từ 1 |

```json
{
  "items": [
    {
      "jobId": "...",
      "title": "Frontend Intern",
      "companyName": "Sao Mai Tech",
      "skills": ["React", "JavaScript"],
      "employmentType": "INTERNSHIP",
      "workMode": "HYBRID",
      "location": "TP. Hồ Chí Minh",
      "salaryMin": 4000000,
      "salaryMax": 6000000,
      "deadline": "2027-01-12T17:00:00Z"
    }
  ],
  "page": 1,
  "pageSize": 6,
  "totalItems": 8,
  "totalPages": 2
}
```

`salaryMin` và `salaryMax` cùng là `null` nghĩa là thỏa thuận. `location` có thể là `null` với tin Remote.
