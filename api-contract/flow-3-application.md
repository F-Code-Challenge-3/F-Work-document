# API Flow 3: Ứng tuyển và tuyển chọn

Khuôn response, lỗi chung, kiểu dữ liệu: [quy-uoc-chung.md](quy-uoc-chung.md). Các bước chuyển trạng thái: [state machine](../business/state-machine.md) mục 1 và 6.

| API | Việc | UC |
|---|---|---|
| `GET /api/v1/candidate/cvs` | Kho CV của mình | UC-10 |
| `POST /api/v1/candidate/cvs` | Tải CV lên | UC-10 |
| `PUT /api/v1/candidate/cvs/{cvId}` | Đổi tên CV | UC-10 |
| `DELETE /api/v1/candidate/cvs/{cvId}` | Xóa CV | UC-10 |
| `GET /api/v1/candidate/cvs/{cvId}/file` | Xem file CV | UC-10 |
| `POST /api/v1/candidate/applications` | Nộp hồ sơ | UC-11 |
| `GET /api/v1/candidate/applications` | Danh sách hồ sơ đã nộp | UC-12 |
| `GET /api/v1/candidate/applications/{applicationId}` | Chi tiết hồ sơ của mình | UC-12 |
| `GET /api/v1/candidate/applications/{applicationId}/cv` | Xem bản CV đã nộp | UC-12 |
| `POST /api/v1/candidate/applications/{applicationId}/withdraw` | Rút hồ sơ | UC-13 |
| `GET /api/v1/recruiter/jobs/{jobId}/applications` | Hồ sơ nộp vào một tin | UC-14 |
| `GET /api/v1/recruiter/applications/{applicationId}` | Chi tiết hồ sơ | UC-14 |
| `GET /api/v1/recruiter/applications/{applicationId}/cv` | Xem bản CV đã nộp | UC-14 |
| `POST /api/v1/recruiter/applications/{applicationId}/start-screening` | Bắt đầu sàng lọc | UC-14 |
| `PUT /api/v1/recruiter/applications/{applicationId}/note` | Ghi chú nội bộ | UC-14 |
| `POST /api/v1/recruiter/applications/{applicationId}/reject` | Từ chối hồ sơ | UC-14 |
| `POST /api/v1/recruiter/applications/{applicationId}/interviews` | Mời phỏng vấn, hẹn vòng tiếp theo | UC-16 |
| `PUT /api/v1/recruiter/interviews/{interviewId}` | Đổi lịch | UC-16 |
| `PUT /api/v1/recruiter/interviews/{interviewId}/feedback` | Ghi nhận xét nội bộ | UC-16 |
| `POST /api/v1/candidate/interviews/{interviewId}/confirm` | Xác nhận tham gia | UC-16 |
| `POST /api/v1/candidate/interviews/{interviewId}/request-reschedule` | Xin đổi lịch | UC-16 |
| `POST /api/v1/recruiter/applications/{applicationId}/offer` | Gửi đề nghị | UC-17 |
| `POST /api/v1/recruiter/applications/{applicationId}/offer/withdraw` | Rút đề nghị | UC-17 |
| `POST /api/v1/candidate/applications/{applicationId}/offer/accept` | Chấp nhận đề nghị | UC-17 |
| `POST /api/v1/candidate/applications/{applicationId}/offer/decline` | Từ chối đề nghị | UC-17 |
| `GET /api/v1/notifications` | Danh sách thông báo | UC-18 |
| `POST /api/v1/notifications/{notificationId}/read` | Đánh dấu đã đọc | UC-18 |

## Trạng thái nào hiện nút nào

| Trạng thái | Ứng viên | Recruiter |
|---|---|---|
| `SUBMITTED` | Rút hồ sơ | Bắt đầu sàng lọc, từ chối |
| `SCREENING`, `ASSESSMENT` | Rút hồ sơ | Mời phỏng vấn, từ chối |
| `INTERVIEW` | Rút hồ sơ, xác nhận hoặc xin đổi lịch | Đổi lịch, hẹn vòng tiếp theo, gửi đề nghị, từ chối |
| `OFFERED` | Chấp nhận, từ chối đề nghị | Rút đề nghị |
| `HIRED`, `REJECTED`, `WITHDRAWN`, `NO_AGREEMENT` | Không có | Không có |

- Gọi API ngoài bảng này trả `409 INVALID_STATUS`, trạng thái giữ nguyên (BR-021).
- Ghi chú nội bộ và nhận xét phỏng vấn ghi được ở mọi trạng thái.
- P1 chưa có bài đánh giá, nên chưa hồ sơ nào vào `ASSESSMENT`.

BE: mỗi lần đổi trạng thái, trong **một transaction**, khóa dòng hồ sơ, đọc lại trạng thái, đổi, ghi lịch sử và thông báo. Commit xong mới đẩy SignalR (BR-026, BR-029).

## UC-10: Kho CV

`GET /api/v1/candidate/cvs` trả mảng, không phân trang vì tối đa 5 CV:

```json
[
  {
    "cvId": "...",
    "name": "CV Frontend",
    "fileSize": 1048576,
    "hasText": true,
    "uploadedAt": "2027-01-05T08:00:00Z"
  }
]
```

`hasText` là `false` với CV scan: vẫn dùng được, FE báo "AI không đọc được nội dung CV này" (UC-10/ALT-1).

`POST /api/v1/candidate/cvs` gửi `FormData`, trả `201` với CV vừa tải:

| Trường | Bắt buộc | Quy tắc |
|---|---|---|
| `file` | có | PDF, tối đa 5 MB (5 × 1024 × 1024 byte). BE kiểm tra nội dung file, không tin đuôi file |
| `name` | có | Tối đa 100 ký tự |

- File sai loại hoặc quá lớn trả `VALIDATION_FAILED` cho ô `file`.
- `PUT .../{cvId}` gửi `{ name }`, trả CV mới nhất. `DELETE .../{cvId}` trả `null`.
- Không có API thay file. Muốn đổi nội dung thì tải CV mới.
- `GET .../{cvId}/file` trả PDF. Cách mở: [quy ước chung](quy-uoc-chung.md) mục 8.

| HTTP | `errorCode` | Khi nào |
|---|---|---|
| 422 | `CV_LIMIT_REACHED` | Đã có 5 CV. FE yêu cầu xóa bớt |

## UC-11: Nộp hồ sơ

Trước khi mở form, FE cần ba thứ:

| Cần biết | Gọi |
|---|---|
| Đã nộp tin này chưa | `GET /api/v1/candidate/applications?jobId=...`. Có hồ sơ khác `WITHDRAWN` thì thay nút bằng "Xem hồ sơ đã nộp" |
| eKYC xong chưa | `GET /api/v1/candidate/identity-verification` |
| Chọn CV nào | `GET /api/v1/candidate/cvs` |

`POST /api/v1/candidate/applications`

| Trường | Bắt buộc | Quy tắc |
|---|---|---|
| `jobId` | có | |
| `cvId` | có | Một CV trong kho của mình |
| `coverLetter` | không | Tối đa 5000 ký tự |
| `isAiAllowed` | có | `true` chỉ khi ứng viên tự chọn đồng ý. FE không được chọn sẵn |
| `aiConsentVersion` | có | Phiên bản nội dung đang hiện trên form, hiện tại là `v1` |

- Trả `201` với chi tiết hồ sơ (khuôn ở UC-12). Không chờ AI.
- BE, trong một transaction: tạo hồ sơ `SUBMITTED`, ghi lịch sử, tạo thông báo cho Recruiter, và tạo tác vụ AI nếu `isAiAllowed` là `true` và CV đọc được chữ.

| HTTP | `errorCode` | Khi nào | FE làm gì |
|---|---|---|---|
| 422 | `IDENTITY_NOT_VERIFIED` | eKYC chưa `APPROVED` (BR-007) | Giải thích, dẫn tới trang eKYC |
| 409 | `ALREADY_APPLIED` | Đã có hồ sơ chưa rút cho tin này (BR-019) | Mở hồ sơ hiện có |
| 422 | `OWN_JOB` | Tin của chính doanh nghiệp mình (BR-004) | Báo không ứng tuyển được |
| 409 | `JOB_NOT_OPEN` | Tin vừa đóng, bị ẩn hoặc hết hạn (BR-016) | Báo tin không còn nhận hồ sơ |

**Nội dung đồng ý dùng AI, phiên bản `v1`** (BR-034), FE hiện nguyên văn cạnh ô chọn:

> AI đọc phần chữ trong CV bạn chọn và đối chiếu với yêu cầu của tin này, để nhà tuyển dụng đọc nhanh hơn. Trước khi gửi, hệ thống tự động che họ tên, email, số điện thoại, địa chỉ, ngày sinh, giới tính và không gửi ảnh; việc che tự động có thể còn sót. Bên xử lý: **[tên nhà cung cấp LLM]**. AI không quyết định kết quả tuyển dụng. Không đồng ý thì bạn vẫn nộp hồ sơ bình thường và không bị coi là điểm trừ.

Điền tên nhà cung cấp khi nhóm chốt LLM. Sau khi có người dùng thật, đổi câu chữ thì phải tăng phiên bản.

## UC-12: Theo dõi hồ sơ

`GET /api/v1/candidate/applications?group=ACTIVE&page=1`, nộp sau đứng trước:

| Tham số | Ý nghĩa |
|---|---|
| `group` | `ACTIVE`: đang xử lý. `ENDED`: đã kết thúc. Bỏ trống: tất cả |
| `jobId` | Chỉ lấy hồ sơ nộp vào tin này |
| `page` | Bắt đầu từ 1 |

```json
{
  "items": [
    {
      "applicationId": "...",
      "jobId": "...",
      "jobTitle": "Frontend Intern",
      "companyName": "Sao Mai Tech",
      "status": "INTERVIEW",
      "submittedAt": "2027-01-05T08:00:00Z",
      "statusChangedAt": "2027-01-07T03:00:00Z"
    }
  ],
  "page": 1,
  "pageSize": 10,
  "totalItems": 1,
  "totalPages": 1
}
```

`GET /api/v1/candidate/applications/{applicationId}`:

```json
{
  "applicationId": "...",
  "jobId": "...",
  "jobTitle": "Frontend Intern",
  "companyName": "Sao Mai Tech",
  "status": "INTERVIEW",
  "submittedAt": "2027-01-05T08:00:00Z",
  "cv": { "name": "CV Frontend", "hasText": true },
  "coverLetter": "Em muốn ứng tuyển vị trí này vì...",
  "isAiAllowed": true,
  "history": [
    { "status": "SUBMITTED", "changedBy": "CANDIDATE", "reason": null, "changedAt": "2027-01-05T08:00:00Z" },
    { "status": "SCREENING", "changedBy": "RECRUITER", "reason": null, "changedAt": "2027-01-06T02:00:00Z" },
    { "status": "INTERVIEW", "changedBy": "RECRUITER", "reason": null, "changedAt": "2027-01-07T03:00:00Z" }
  ],
  "interviews": [
    {
      "interviewId": "...",
      "startsAt": "2027-01-12T07:00:00Z",
      "mode": "ONLINE",
      "location": "https://meet.example.com/abc",
      "note": "Chuẩn bị giới thiệu một dự án.",
      "status": "PENDING",
      "rescheduleReason": null
    }
  ],
  "offer": null
}
```

- `history` xếp cũ trước. `changedBy` là `CANDIDATE` hoặc `RECRUITER`. Lý do bị từ chối nằm ở `reason` của dòng cuối (UC-12/ALT-1).
- `interviews` xếp theo `startsAt`. Trạng thái lịch: `PENDING`, `CONFIRMED`, `RESCHEDULE_REQUESTED`, `CANCELLED`.
- `cv` là `null` khi hồ sơ kết thúc quá 90 ngày, vì bản CV đã bị xóa (BR-047).
- Ghi chú nội bộ, nhận xét phỏng vấn và kết quả AI **không có** trong khuôn này (UC-12/AC-3, UC-16/AC-2).

Việc cần làm tiếp:

| Khi | Hiện |
|---|---|
| Có lịch `PENDING` chưa tới giờ | Xác nhận hoặc xin đổi lịch phỏng vấn |
| `OFFERED` | Trả lời đề nghị trước `respondBy` |
| Trạng thái đang xử lý khác | Chờ nhà tuyển dụng |

## UC-13: Rút hồ sơ

`POST /api/v1/candidate/applications/{applicationId}/withdraw` gửi `{ reason }`. `reason` không bắt buộc, tối đa 500 ký tự. Trả chi tiết hồ sơ.

Đang `OFFERED` thì dùng API từ chối đề nghị (UC-17).

## UC-14: Sàng lọc hồ sơ

`GET /api/v1/recruiter/jobs/{jobId}/applications?status=SUBMITTED&page=1`, nộp trước đứng trước. Bỏ `status` thì lấy tất cả.

```json
{
  "items": [
    {
      "applicationId": "...",
      "candidateName": "Nguyễn Văn A",
      "status": "SUBMITTED",
      "submittedAt": "2027-01-05T08:00:00Z"
    }
  ],
  "page": 1,
  "pageSize": 10,
  "totalItems": 1,
  "totalPages": 1
}
```

- Không có điểm AI và không có tham số sắp xếp (UC-14/AC-3).
- Nhãn "Đã xác thực" là nhãn cố định: chỉ người đã eKYC mới nộp được hồ sơ (BR-007). BE không gửi gì về eKYC cho Recruiter.

`GET /api/v1/recruiter/applications/{applicationId}`:

```json
{
  "applicationId": "...",
  "jobId": "...",
  "jobTitle": "Frontend Intern",
  "candidateName": "Nguyễn Văn A",
  "status": "INTERVIEW",
  "submittedAt": "2027-01-05T08:00:00Z",
  "cv": { "name": "CV Frontend", "hasText": true },
  "coverLetter": "Em muốn ứng tuyển vị trí này vì...",
  "internalNote": "Hỏi thêm về Docker",
  "history": [
    { "status": "SUBMITTED", "changedBy": "CANDIDATE", "reason": null, "changedAt": "2027-01-05T08:00:00Z" },
    { "status": "SCREENING", "changedBy": "RECRUITER", "reason": null, "changedAt": "2027-01-06T02:00:00Z" },
    { "status": "INTERVIEW", "changedBy": "RECRUITER", "reason": null, "changedAt": "2027-01-07T03:00:00Z" }
  ],
  "interviews": [
    {
      "interviewId": "...",
      "startsAt": "2027-01-12T07:00:00Z",
      "mode": "ONLINE",
      "location": "https://meet.example.com/abc",
      "note": "Chuẩn bị giới thiệu một dự án.",
      "status": "RESCHEDULE_REQUESTED",
      "rescheduleReason": "Trùng lịch thi",
      "feedback": null
    }
  ],
  "offer": null,
  "aiAnalysis": { "status": "QUEUED", "result": null }
}
```

- `aiAnalysis`: xem [flow-4-ai.md](flow-4-ai.md). `cv` và `aiAnalysis` là `null` khi hồ sơ kết thúc quá 90 ngày.
- `GET .../cv` trả PDF và ghi nhật ký truy cập (BR-046).
- `POST .../start-screening` không có body.
- `PUT .../note` gửi `{ note }`, tối đa 2000 ký tự, `null` để xóa.
- `POST .../reject` gửi `{ reason }`, **bắt buộc**, tối đa 500 ký tự. FE hiện sẵn vài lý do để chọn, kèm ô "Lý do khác", và báo trước là ứng viên sẽ đọc được. Gửi lên là câu chữ hoàn chỉnh.

## UC-16: Phỏng vấn

Mời phỏng vấn (`POST .../applications/{applicationId}/interviews`, trả `201`) và đổi lịch (`PUT .../interviews/{interviewId}`) gửi cùng các trường:

| Trường | Bắt buộc | Quy tắc |
|---|---|---|
| `startsAt` | có | Ở tương lai |
| `mode` | có | `IN_PERSON`: trực tiếp. `ONLINE`: qua mạng |
| `location` | có | Địa chỉ nếu `IN_PERSON`, link nếu `ONLINE`. Tối đa 300 ký tự |
| `note` | không | Lời nhắn cho ứng viên, tối đa 1000 ký tự |

- Hồ sơ ở `SCREENING` hoặc `ASSESSMENT` thì chuyển sang `INTERVIEW`. Đã ở `INTERVIEW` thì giữ nguyên và thêm một vòng.
- Mỗi hồ sơ chỉ có một lịch chưa diễn ra. Còn lịch chưa tới giờ mà mời tiếp thì trả `INVALID_STATUS`; FE hiện nút "Đổi lịch" thay cho "Mời phỏng vấn".
- Đổi lịch xong, lịch về `PENDING`, `rescheduleReason` về `null`, ứng viên phải xác nhận lại (UC-16/AC-1).
- `PUT .../feedback` gửi `{ feedback }`, tối đa 2000 ký tự.
- Hồ sơ rời `INTERVIEW` thì lịch chưa diễn ra tự chuyển `CANCELLED`.

Phía ứng viên:

| API | Gửi lên | Dùng được khi lịch đang |
|---|---|---|
| `POST .../interviews/{interviewId}/confirm` | Không có | `PENDING` |
| `POST .../interviews/{interviewId}/request-reschedule` | `{ reason }`, bắt buộc, tối đa 500 ký tự | `PENDING`, `CONFIRMED` |

Mọi API phỏng vấn trả chi tiết hồ sơ theo khuôn của người gọi, vì nút bấm nằm ở trang đó.

## UC-17: Đề nghị nhận việc

`POST /api/v1/recruiter/applications/{applicationId}/offer`

| Trường | Bắt buộc | Quy tắc |
|---|---|---|
| `salary` | có | Lớn hơn 0, VND mỗi tháng |
| `startDate` | có | Ngày, không ở quá khứ |
| `respondBy` | có | Ở tương lai, hết ngày theo giờ Việt Nam |
| `message` | không | Tối đa 1000 ký tự |

Khi đó `offer` trong chi tiết hồ sơ của cả hai bên là:

```json
{
  "salary": 5000000,
  "startDate": "2027-02-01",
  "respondBy": "2027-01-20T16:59:59Z",
  "message": "Rất mong bạn tham gia nhóm."
}
```

| API | Gửi lên | Hồ sơ chuyển sang |
|---|---|---|
| `POST .../offer/accept` (ứng viên) | Không có | `HIRED` |
| `POST .../offer/decline` (ứng viên) | `{ reason }`, không bắt buộc, tối đa 500 ký tự | `NO_AGREEMENT` |
| `POST .../offer/withdraw` (Recruiter) | `{ reason }`, bắt buộc, tối đa 500 ký tự | `NO_AGREEMENT` |

- Bốn API trả chi tiết hồ sơ theo khuôn của người gọi.
- Quá `respondBy` ứng viên vẫn trả lời được, hồ sơ không tự kết thúc (UC-17/ALT-3). FE hiện "Đã quá hạn phản hồi".
- Recruiter gọi API chấp nhận của hồ sơ này nhận `404`, vì hồ sơ không thuộc phía ứng viên của họ (UC-17/AC-2).

## UC-18: Thông báo

`GET /api/v1/notifications?page=1`, mới đứng trước:

```json
{
  "items": [
    {
      "notificationId": "...",
      "role": "CANDIDATE",
      "type": "INTERVIEW_SCHEDULED",
      "jobId": "...",
      "jobTitle": "Frontend Intern",
      "applicationId": "...",
      "isRead": false,
      "createdAt": "2027-01-07T03:00:00Z"
    }
  ],
  "page": 1,
  "pageSize": 10,
  "totalItems": 1,
  "totalPages": 1,
  "unreadCount": 1
}
```

- `unreadCount` đếm mọi thông báo chưa đọc, không chỉ trong trang này.
- Thông báo về eKYC và doanh nghiệp có `jobId`, `jobTitle`, `applicationId` là `null`.
- `POST /api/v1/notifications/{notificationId}/read` trả `null`. Gọi lại lần nữa vẫn được.
- Bấm vào thông báo có `role` khác vai trò đang dùng thì FE chuyển vai trò trước (UC-18/ALT-2).

FE ghép câu từ `type` và `jobTitle`:

| `type` | `role` | Câu hiển thị | Mở trang |
|---|---|---|---|
| `IDENTITY_APPROVED` | `CANDIDATE` | Danh tính của bạn đã được xác thực | eKYC |
| `IDENTITY_REJECTED` | `CANDIDATE` | Yêu cầu xác thực danh tính bị từ chối | eKYC |
| `APPLICATION_SCREENING` | `CANDIDATE` | Hồ sơ của bạn vào tin … đang được xem xét | Chi tiết hồ sơ |
| `APPLICATION_REJECTED` | `CANDIDATE` | Hồ sơ của bạn vào tin … không phù hợp | Chi tiết hồ sơ |
| `INTERVIEW_SCHEDULED` | `CANDIDATE` | Bạn có lịch phỏng vấn cho tin …, hãy xác nhận | Chi tiết hồ sơ |
| `INTERVIEW_RESCHEDULED` | `CANDIDATE` | Lịch phỏng vấn cho tin … đã đổi, hãy xác nhận lại | Chi tiết hồ sơ |
| `OFFER_SENT` | `CANDIDATE` | Bạn có đề nghị nhận việc cho tin … | Chi tiết hồ sơ |
| `OFFER_WITHDRAWN` | `CANDIDATE` | Nhà tuyển dụng đã rút đề nghị cho tin … | Chi tiết hồ sơ |
| `COMPANY_APPROVED` | `RECRUITER` | Doanh nghiệp của bạn đã được xác minh | Doanh nghiệp |
| `COMPANY_REJECTED` | `RECRUITER` | Yêu cầu xác minh doanh nghiệp bị từ chối | Doanh nghiệp |
| `JOB_APPROVED` | `RECRUITER` | Tin … đã được đăng | Tin của doanh nghiệp |
| `JOB_REJECTED` | `RECRUITER` | Tin … bị từ chối | Tin của doanh nghiệp |
| `APPLICATION_SUBMITTED` | `RECRUITER` | Có hồ sơ mới vào tin … | Chi tiết hồ sơ |
| `APPLICATION_WITHDRAWN` | `RECRUITER` | Một ứng viên đã rút hồ sơ khỏi tin … | Chi tiết hồ sơ |
| `INTERVIEW_CONFIRMED` | `RECRUITER` | Ứng viên đã xác nhận lịch phỏng vấn cho tin … | Chi tiết hồ sơ |
| `INTERVIEW_RESCHEDULE_REQUESTED` | `RECRUITER` | Ứng viên xin đổi lịch phỏng vấn cho tin … | Chi tiết hồ sơ |
| `OFFER_ACCEPTED` | `RECRUITER` | Ứng viên đã chấp nhận đề nghị cho tin … | Chi tiết hồ sơ |
| `OFFER_DECLINED` | `RECRUITER` | Ứng viên đã từ chối đề nghị cho tin … | Chi tiết hồ sơ |
| `AI_ANALYSIS_DONE` | `RECRUITER` | AI đã xử lý xong một hồ sơ vào tin … | Chi tiết hồ sơ |
| `OFFER_OVERDUE` | Cả hai, mỗi bên một thông báo | Đề nghị cho tin … đã quá hạn phản hồi | Chi tiết hồ sơ |

### Realtime

- Kết nối SignalR tới `/hubs/notifications`, đưa access token qua `accessTokenFactory`.
- Server gửi sự kiện `notificationReceived`, dữ liệu là **một phần tử của `items`** ở trên.
- Nhận được thì FE tăng số trên chuông. Đang mở đúng hồ sơ có `applicationId` đó thì gọi lại API chi tiết để cập nhật (UC-12/AC-1).
- Mất kết nối: tự kết nối lại, rồi tải lại danh sách thông báo và trang đang mở (UC-18/EXC-1).
