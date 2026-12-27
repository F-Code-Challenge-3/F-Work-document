# API Flow 2: Tin tuyển dụng

Khuôn response, lỗi chung, kiểu dữ liệu: [quy-uoc-chung.md](quy-uoc-chung.md). Các bước chuyển trạng thái: [state machine](../business/state-machine.md) mục 2.

| API | Việc | UC |
|---|---|---|
| `GET /api/v1/jobs` | Tìm tin đang đăng | UC-09 |
| `GET /api/v1/jobs/{jobId}` | Xem một tin đang đăng | UC-09 |
| `POST /api/v1/recruiter/jobs` | Tạo tin nháp | UC-07 |
| `PUT /api/v1/recruiter/jobs/{jobId}` | Sửa tin nháp hoặc tin bị từ chối | UC-07 |
| `POST /api/v1/recruiter/jobs/{jobId}/submit` | Gửi duyệt | UC-07 |
| `GET /api/v1/recruiter/jobs` | Danh sách tin của doanh nghiệp | UC-08 |
| `GET /api/v1/recruiter/jobs/{jobId}` | Xem một tin của doanh nghiệp | UC-08 |
| `POST /api/v1/recruiter/jobs/{jobId}/close` | Đóng tin | UC-08 |
| `POST /api/v1/recruiter/jobs/{jobId}/copy` | Tạo bản sao | UC-08 |

Admin duyệt tin: [flow-5-admin.md](flow-5-admin.md).

## Khuôn chi tiết tin

Dùng chung cho trang công khai, trang Recruiter và trang Admin:

```json
{
  "jobId": "...",
  "title": "Frontend Intern",
  "description": "Làm giao diện web bằng React cùng nhóm sản phẩm.",
  "skills": ["React", "JavaScript"],
  "requirements": [
    { "jobRequirementId": "...", "content": "Đã làm ít nhất một dự án React", "isRequired": true },
    { "jobRequirementId": "...", "content": "Biết dùng Docker", "isRequired": false }
  ],
  "workSchedule": "Thứ 2 đến thứ 6, 8:30 đến 17:30",
  "employmentType": "INTERNSHIP",
  "workMode": "HYBRID",
  "location": "TP. Hồ Chí Minh",
  "isSalaryNegotiable": false,
  "salaryMin": 4000000,
  "salaryMax": 6000000,
  "deadline": "2027-01-31T16:59:59Z",
  "company": {
    "name": "Sao Mai Tech",
    "address": "TP. Hồ Chí Minh",
    "website": "https://example.com",
    "description": "Công ty phần mềm 50 người."
  }
}
```

Trang Recruiter và Admin có thêm:

```json
{
  "status": "REJECTED",
  "rejectReason": "Tin chưa ghi rõ thời gian làm việc",
  "submittedAt": "2027-01-05T08:00:00Z"
}
```

- `skills` là nhãn ngắn để lọc tin. `requirements` là từng dòng yêu cầu để AI đối chiếu với CV (UC-19).
- Thỏa thuận: `isSalaryNegotiable` là `true`, hai trường lương là `null`.
- Bản nháp có thể có nhiều trường là `null`.
- `rejectReason` chỉ có khi `status` là `REJECTED`.

## UC-07: Tạo tin và gửi duyệt

`POST /api/v1/recruiter/jobs` tạo tin `DRAFT`, trả `201`. `PUT /api/v1/recruiter/jobs/{jobId}` lưu lại, trạng thái giữ nguyên. Cả hai gửi các trường sau và trả chi tiết tin:

| Trường | Lưu nháp | Gửi duyệt | Quy tắc |
|---|---|---|---|
| `title` | có | có | Tối đa 150 ký tự |
| `description` | không | có | Tối đa 5000 ký tự |
| `skills` | không | có, ít nhất 1 | Tối đa 20 mục, mỗi mục tối đa 50 ký tự |
| `requirements` | không | có, ít nhất 1 | Tối đa 20 dòng `{ content, isRequired }`, `content` tối đa 300 ký tự |
| `workSchedule` | không | có | Tối đa 200 ký tự |
| `employmentType` | không | có | `FULL_TIME`, `PART_TIME`, `INTERNSHIP` |
| `workMode` | không | có | `ONSITE`, `HYBRID`, `REMOTE`, `FLEXIBLE` |
| `location` | không | có với `ONSITE`, `HYBRID` | Tối đa 200 ký tự |
| `isSalaryNegotiable` | không | không | `true` là "Thỏa thuận". Không gửi thì coi là `false` |
| `salaryMin`, `salaryMax` | không | có, trừ khi thỏa thuận | `0 < salaryMin ≤ salaryMax`, VND mỗi tháng |
| `deadline` | không | có, ở tương lai | Hết ngày cuối nhận hồ sơ theo giờ Việt Nam |

- Lưu nháp chỉ chặn thiếu tiêu đề và quá độ dài. Các lỗi còn lại chờ tới lúc gửi duyệt.
- `isSalaryNegotiable` là `true` thì BE bỏ hai trường lương.
- Sửa tin không ở `DRAFT` hoặc `REJECTED` trả `INVALID_STATUS` (UC-08/AC-2).

`POST /api/v1/recruiter/jobs/{jobId}/submit` không có body, gửi duyệt nội dung **đã lưu**. FE lưu bằng `PUT` trước rồi mới gọi. Trả chi tiết tin với `status` là `PENDING_REVIEW`.

BE kiểm tra doanh nghiệp trước, nội dung tin sau. Nội dung thiếu hoặc sai trả `VALIDATION_FAILED` kèm `errors` cho từng ô.

| HTTP | `errorCode` | Khi nào |
|---|---|---|
| 422 | `COMPANY_NOT_VERIFIED` | Doanh nghiệp chưa `APPROVED` (BR-009). FE hiện link tới trang doanh nghiệp |

## UC-08: Quản lý tin

`GET /api/v1/recruiter/jobs?status=PUBLISHED&page=1`, bỏ `status` thì lấy tất cả. Tạo sau đứng trước.

```json
{
  "items": [
    {
      "jobId": "...",
      "title": "Frontend Intern",
      "status": "PUBLISHED",
      "deadline": "2027-01-31T16:59:59Z",
      "applicationCount": 12
    }
  ],
  "page": 1,
  "pageSize": 10,
  "totalItems": 1,
  "totalPages": 1
}
```

- `applicationCount` tính mọi hồ sơ, kể cả đã rút.
- `GET /api/v1/recruiter/jobs/{jobId}` trả chi tiết tin kèm phần thêm, ở mọi trạng thái. Tin của doanh nghiệp khác trả `404` (UC-08/EXC-1).
- `POST .../close`: chỉ đóng được tin `PUBLISHED`, trạng thái khác trả `INVALID_STATUS`. Hồ sơ đã nộp vẫn xử lý tiếp (BR-016).
- `POST .../copy`: tạo tin `DRAFT` mới cùng nội dung, từ tin ở bất kỳ trạng thái nào. Trả `201` với chi tiết tin mới, FE chuyển tới `jobId` mới để sửa.

## UC-09: Tìm và xem tin

`GET /api/v1/jobs`: chỉ trả tin `PUBLISHED` còn hạn, mới đăng đứng trước.

| Tham số | Ý nghĩa |
|---|---|
| `keyword` | Tìm trong tiêu đề và tên doanh nghiệp |
| `skill`, `location` | Tìm gần đúng, không phân biệt chữ hoa |
| `employmentType` | `FULL_TIME`, `PART_TIME`, `INTERNSHIP` |
| `workMode` | `ONSITE`, `HYBRID`, `REMOTE`, `FLEXIBLE` |
| `minSalary` | VND. Giữ tin có `salaryMax >= minSalary` và mọi tin thỏa thuận |
| `page` | Bắt đầu từ 1 |

Dùng nhiều tham số thì tin phải thỏa tất cả (UC-09/AC-2).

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
      "deadline": "2027-01-31T16:59:59Z"
    }
  ],
  "page": 1,
  "pageSize": 6,
  "totalItems": 8,
  "totalPages": 2
}
```

`salaryMin` và `salaryMax` cùng là `null` nghĩa là thỏa thuận. `location` có thể là `null` với tin Remote.

`GET /api/v1/jobs/{jobId}` trả chi tiết tin. Tin không tồn tại, chưa duyệt, bị ẩn, đã đóng hoặc hết hạn đều trả `404 JOB_NOT_FOUND`, FE hiện "Tin không còn khả dụng" (UC-09/EXC-1).
