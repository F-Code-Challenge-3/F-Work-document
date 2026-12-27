# API: quy ước chung

Áp dụng cho mọi API của F-Work. FE dựng dữ liệu giả và BE viết code theo cùng một khuôn. Cần khác thì sửa tài liệu trước, báo bên kia, rồi mới sửa code.

| File | Nội dung |
|---|---|
| [flow-1-account.md](flow-1-account.md) | UC-01 đến UC-06: tài khoản, hồ sơ cá nhân, eKYC, doanh nghiệp |
| [flow-2-job.md](flow-2-job.md) | UC-07 đến UC-09: tin tuyển dụng |
| [flow-3-application.md](flow-3-application.md) | UC-10 đến UC-18: CV, ứng tuyển, phỏng vấn, đề nghị, thông báo |
| [flow-4-ai.md](flow-4-ai.md) | UC-19: AI phân tích hồ sơ |
| [flow-5-admin.md](flow-5-admin.md) | UC-26, UC-27: duyệt xác minh, kiểm duyệt tin |

Hiện có đủ giai đoạn P1. API của P2 viết thêm khi bắt đầu P2.

## 1. Đường dẫn và quyền

Phần ngay sau `/api/v1` cho biết ai gọi được:

| Đường dẫn | Ai gọi được |
|---|---|
| `/api/v1/auth/...`, `/api/v1/jobs...` | Mọi người, kể cả khách |
| `/api/v1/candidate/...` | Tài khoản có vai trò `CANDIDATE` |
| `/api/v1/recruiter/...` | Tài khoản có vai trò `RECRUITER` |
| `/api/v1/admin/...` | Tài khoản có vai trò `ADMIN` |
| `/api/v1/notifications...` | Mọi tài khoản đã đăng nhập |

- API cần đăng nhập nhận header `Authorization: Bearer <accessToken>`. `apiClient` của FE tự gắn.
- Có đúng vai trò vẫn chưa đủ: BE luôn lọc theo chủ sở hữu, tài nguyên của người khác trả `404` (BR-003).
- `/candidate/...` và `/recruiter/...` luôn lấy tài khoản từ token. Không có API nào nhận `accountId` do FE gửi lên.

## 2. Khuôn response

Thành công:

```json
{
  "isSuccess": true,
  "code": 200,
  "errorCode": null,
  "message": "Success",
  "value": { "jobId": "..." },
  "errors": [],
  "traceId": "...",
  "timestamp": "2027-01-05T08:00:00Z"
}
```

Lỗi:

```json
{
  "isSuccess": false,
  "code": 400,
  "errorCode": "VALIDATION_FAILED",
  "message": "Validation failed.",
  "value": null,
  "errors": [{ "field": "email", "message": "Email cần có dạng ten@example.com" }],
  "traceId": "...",
  "timestamp": "2027-01-05T08:00:00Z"
}
```

- `apiClient` của FE đã bóc sẵn khuôn này: thành công thì trả `value`, lỗi thì ném `ApiError`. Các file flow **chỉ mô tả phần `value`**.
- `errors[].message` viết tiếng Việt, FE hiện ngay dưới ô có tên `field`. Ô nằm trong danh sách viết kèm vị trí: `experiences[0].endDate`.
- `message` chỉ dành cho người code. FE chọn câu hiển thị theo `errorCode`.
- HTTP `201` khi tạo mới, `202` khi việc chạy nền, còn lại `200`. Không có gì để trả thì `value` là `null`.

## 3. Kiểu dữ liệu

| Loại | Cách viết | Ví dụ |
|---|---|---|
| ID | Chuỗi UUID | `"0193f2a1-7c1e-7d3b-9a52-4f6e8d0b1c2d"` |
| Thời điểm | ISO 8601, giờ UTC | `"2027-01-12T07:00:00Z"` |
| Ngày, không có giờ | `YYYY-MM-DD` | `"2027-02-01"` |
| Tiền | Số nguyên, VND | `4000000` |
| Trạng thái, loại | `UPPER_SNAKE_CASE` | `"PENDING_REVIEW"` |
| Không có giá trị | `null`, không dùng chuỗi rỗng | `null` |

**Giờ Việt Nam.** BE chỉ nhận và trả giờ UTC, FE đổi ở hai đầu:

| Ô nhập | FE gửi lên |
|---|---|
| Hạn nộp, hạn phản hồi (chọn ngày) | Hết ngày đó: `new Date("2027-01-12T23:59:59+07:00").toISOString()` |
| Giờ phỏng vấn (chọn ngày và giờ) | Đúng giờ đó: `new Date("2027-01-12T14:00:00+07:00").toISOString()` |

Thiếu `+07:00` thì kết quả phụ thuộc múi giờ của máy người dùng.

## 4. Gửi và nhận

- Tên trường viết camelCase. BE cắt khoảng trắng hai đầu và bỏ qua trường lạ.
- `PUT` thay **toàn bộ**: trường nào không gửi thì bị xóa trắng. Vì vậy luôn gửi đủ mọi trường của form.
- Trừ khi ghi khác, API thay đổi dữ liệu trả về **bản chi tiết mới nhất**, cùng khuôn với API xem chi tiết. FE đưa thẳng vào state, không cần gọi lại `GET`.
- Link do người dùng nhập phải bắt đầu bằng `https://` hoặc `http://`. BE từ chối các dạng khác, ví dụ `javascript:`.

## 5. Phân trang

Gửi `?page=1` (trang đầu là 1). Danh sách có phân trang luôn trả về:

```json
{
  "items": [],
  "page": 1,
  "pageSize": 10,
  "totalItems": 0,
  "totalPages": 0
}
```

`pageSize` do BE đặt. Trang vượt quá `totalPages` trả `items` rỗng, không phải lỗi.

## 6. Lỗi chung

API nào cũng có thể trả các lỗi này, nên các file flow không nhắc lại:

| HTTP | `errorCode` | Khi nào | FE làm gì |
|---|---|---|---|
| 400 | `VALIDATION_FAILED` | Dữ liệu gửi lên sai | Hiện từng lỗi trong `errors` dưới đúng ô |
| 401 | `SESSION_EXPIRED` | Chưa đăng nhập, hoặc access token hết hạn | Gia hạn phiên (mục 7) |
| 403 | `ROLE_REQUIRED` | Không có vai trò cần thiết | Trang "Không có quyền truy cập" |
| 403 | `ACCOUNT_LOCKED` | Admin đã khóa tài khoản (BR-006) | Kết thúc phiên, báo liên hệ quản trị viên |
| 404 | `JOB_NOT_FOUND`, `CV_NOT_FOUND`, `APPLICATION_NOT_FOUND`, `INTERVIEW_NOT_FOUND`, `COMPANY_NOT_FOUND`, `IDENTITY_VERIFICATION_NOT_FOUND`, `NOTIFICATION_NOT_FOUND` | Không có, hoặc thuộc về người khác | Trang không tìm thấy |
| 409 | `INVALID_STATUS` | Trạng thái hiện tại không cho làm việc này, thường vì bên kia vừa thao tác trước | Báo "Trạng thái đã thay đổi" rồi tải lại dữ liệu |
| 500 | `INTERNAL_ERROR` | Lỗi server | Báo thử lại, gửi `traceId` cho BE |

Lỗi riêng của từng API nằm trong file flow. `errorCode` đã dùng thì không đổi tên.

## 7. Phiên đăng nhập

| | Access token | Refresh token |
|---|---|---|
| Sống bao lâu | 15 phút | 7 ngày |
| Nằm ở đâu | Bộ nhớ của FE, mất khi tải lại trang | Cookie `HttpOnly`, `Secure`, chỉ gửi tới `/api/v1/auth`. JavaScript không đọc được |
| Dùng để | Gọi API | Xin access token mới ở `POST /api/v1/auth/refresh` |

- Gặp `401 SESSION_EXPIRED`: FE gọi refresh **một lần** rồi gửi lại request. Refresh cũng lỗi thì kết thúc phiên, chuyển tới trang đăng nhập.
- Refresh **không** cấp refresh token mới. Mở hai tab, hoặc React chạy chế độ `StrictMode`, đều gọi refresh hai lần cùng lúc; nếu mỗi lần đổi token thì lần sau sẽ bị đăng xuất oan.
- FE và BE nên chạy cùng tên miền chính khi deploy. Khác tên miền thì một số trình duyệt chặn cookie này.
- BE mở CORS cho đúng địa chỉ của FE và cho phép gửi cookie.

## 8. Tải file PDF

API trả file thì trả thẳng nội dung PDF, không bọc khuôn ở mục 2. Khi lỗi vẫn trả khuôn lỗi bình thường.

Access token nằm trong header, nên **không gắn thẳng địa chỉ API vào `<a href>` hay `<iframe src>`**. FE gọi `fetch` có token, lấy `blob()`, rồi mở bằng `URL.createObjectURL(blob)`. Đây cũng là lý do sao chép link tải CV cho người khác thì không mở được (BR-043).
