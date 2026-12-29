# ERD và từ điển dữ liệu

Phạm vi: 20 UC của giai đoạn P1, gồm 16 bảng. Migration của EF Core phải khớp tài liệu này. Cần khác thì sửa ở đây trước.

## 1. Sơ đồ

```mermaid
erDiagram
  Account ||--|{ AccountRole : "có vai trò"
  Account ||--o{ RefreshToken : "phiên đăng nhập"
  Account ||--o| CandidateProfile : "hồ sơ cá nhân"
  Account ||--o{ IdentityVerification : "gửi eKYC"
  Account ||--o{ Notification : "nhận"
  Account ||--o{ AccessLog : "đã xem"
  Account ||--o| Company : "đại diện"
  Account ||--o{ Cv : "kho CV"
  Account ||--o{ Application : "ứng tuyển"
  Company ||--o{ Job : "đăng tin"
  Job ||--o{ JobRequirement : "yêu cầu"
  Job ||--o{ Application : "nhận hồ sơ"
  Cv |o--o{ Application : "bản đã nộp"
  Application ||--|{ ApplicationStatusHistory : "lịch sử"
  Application ||--o{ Interview : "phỏng vấn"
  Application ||--o| Offer : "đề nghị"
  Application |o--o{ AiTask : "phân tích"
```

Đọc ký hiệu: `||` đúng một, `o|` không hoặc một, `o{` không hoặc nhiều, `|{` một hoặc nhiều.

Sơ đồ bỏ bớt cho dễ nhìn: cột ghi người duyệt, người chuyển trạng thái (đều trỏ về `Account`), và `Notification` trỏ tới `Job`, `Application`.

## 2. Quy ước

- Bảng PascalCase, cột snake_case. Khóa chính là `uuid` do server tạo, trừ bảng ghi khác.
- Thời điểm là `timestamptz`, lưu UTC. Tiền là `bigint`, đơn vị VND.
- Enum lưu dạng chữ `UPPER_SNAKE_CASE`. Giá trị trạng thái lấy từ [state machine](../business/state-machine.md).
- Cột **Null** ghi "có" nghĩa là được để trống.
- Số trong `varchar(n)` cũng là giới hạn ký tự của form và validator.
- Tên trường trong API là tên cột viết camelCase: `salary_min` thành `salaryMin`.

## 3. Các bảng

### 3.1. Tài khoản và xác minh

#### Account

Tài khoản đăng nhập, dùng chung cho mọi vai trò.

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `account_id` | uuid | | PK |
| `email` | varchar(254) | | Server đổi về chữ thường trước khi lưu và khi tìm (BR-001) |
| `password_hash` | varchar(200) | | Mật khẩu đã băm (BR-005) |
| `full_name` | varchar(100) | | Họ tên, sửa ở hồ sơ cá nhân (UC-03) |
| `failed_login_count` | smallint | | Số lần sai liên tiếp. Về 0 khi đăng nhập đúng, và ngay khi bị khóa 15 phút (BR-005) |
| `login_locked_until` | timestamptz | có | Sai lần thứ 5 thì đặt thành 15 phút sau (UC-02/EXC-2) |
| `locked_at` | timestamptz | có | Có giá trị nghĩa là Admin đã khóa tài khoản (BR-006) |
| `created_at` | timestamptz | | |

- Unique: `email`
- Check: `email = lower(email)`

#### AccountRole

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `account_id` | uuid | | PK, FK `Account` |
| `role` | varchar(20) | | PK. `CANDIDATE`, `RECRUITER`, `ADMIN` |

`ADMIN` chỉ được tạo bằng seed và không đi cùng vai trò khác (BR-002).

#### RefreshToken

Mỗi dòng là một phiên đăng nhập. Đăng xuất thì xóa dòng, nên phiên cũ không gia hạn được nữa (UC-02/AC-3).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `token_hash` | char(64) | | PK. SHA-256 của token, không lưu token gốc |
| `account_id` | uuid | | FK `Account` |
| `expires_at` | timestamptz | | 7 ngày sau lúc đăng nhập |

#### CandidateProfile

Tạo cùng lúc với tài khoản, nên tài khoản đăng ký nào cũng có đúng một dòng (UC-01, UC-03).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `account_id` | uuid | | PK, FK `Account` |
| `phone` | varchar(11) | có | |
| `about` | varchar(2000) | có | Giới thiệu bản thân |
| `skills` | text[] | | Mặc định rỗng |
| `educations` | jsonb | | Mảng học vấn, mặc định rỗng. Khuôn ở [UC-03](../api-contract/flow-1-account.md) |
| `experiences` | jsonb | | Mảng kinh nghiệm |
| `projects` | jsonb | | Mảng dự án |

#### IdentityVerification

Mỗi lần gửi eKYC là một dòng mới. Trạng thái hiện tại là dòng gửi sau cùng, chưa có dòng nào nghĩa là `NOT_SUBMITTED` (UC-04, UC-26).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `identity_verification_id` | uuid | | PK |
| `account_id` | uuid | | FK `Account` |
| `document_number` | varchar(30) | | Số giấy tờ mẫu (BR-008) |
| `status` | varchar(20) | | `PENDING`, `APPROVED`, `REJECTED` |
| `submitted_at` | timestamptz | | |
| `reviewed_by_account_id` | uuid | có | FK `Account`, Admin đã xử lý |
| `reviewed_at` | timestamptz | có | |
| `reject_reason` | varchar(500) | có | Phải có khi `REJECTED` (BR-010) |

- Unique: `account_id` khi `status IN ('PENDING', 'APPROVED')`, để bấm gửi hai lần không ra hai yêu cầu
- Check: `document_number LIKE 'TEST-%'`, để số giấy tờ thật không vào được database dù code có lỗi
- Index: `status, submitted_at`

#### Company

Gửi lại sau khi bị từ chối thì sửa trên chính dòng này, vì `Job` đã trỏ vào đây (UC-05, UC-26). Chưa có dòng nào nghĩa là `NOT_SUBMITTED`.

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `company_id` | uuid | | PK |
| `owner_account_id` | uuid | | FK `Account`, Recruiter đại diện (BR-011) |
| `name` | varchar(200) | | |
| `tax_code` | varchar(20) | | Mã số thuế mô phỏng (BR-011) |
| `address` | varchar(300) | | |
| `website` | varchar(300) | có | |
| `description` | varchar(2000) | có | |
| `status` | varchar(20) | | `PENDING`, `APPROVED`, `REJECTED` |
| `submitted_at` | timestamptz | | Lần gửi gần nhất |
| `reviewed_by_account_id` | uuid | có | FK `Account`, Admin đã xử lý |
| `reviewed_at` | timestamptz | có | |
| `reject_reason` | varchar(500) | có | Phải có khi `REJECTED` (BR-010) |

- Unique: `owner_account_id`
- Unique: `tax_code`
- Index: `status, submitted_at`

### 3.2. Tin tuyển dụng

#### Job

Nội dung tin chỉ được thiếu khi đang là `DRAFT` hoặc `REJECTED`. Lúc gửi duyệt, server kiểm tra đủ theo BR-012, BR-013 (UC-07, UC-08, UC-09, UC-27).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `job_id` | uuid | | PK |
| `company_id` | uuid | | FK `Company` |
| `title` | varchar(150) | | Bắt buộc cả với bản nháp |
| `description` | varchar(5000) | có | |
| `skills` | text[] | | Nhãn kỹ năng ngắn, dùng cho thẻ tin và bộ lọc. Mặc định rỗng |
| `work_schedule` | varchar(200) | có | Thời gian làm việc |
| `employment_type` | varchar(20) | có | `FULL_TIME`, `PART_TIME`, `INTERNSHIP` |
| `work_mode` | varchar(20) | có | `ONSITE`, `HYBRID`, `REMOTE`, `FLEXIBLE` |
| `location` | varchar(200) | có | Phải có với `ONSITE`, `HYBRID` |
| `is_salary_negotiable` | boolean | | `true` là "Thỏa thuận", khi đó hai cột lương là null |
| `salary_min` | bigint | có | |
| `salary_max` | bigint | có | |
| `deadline` | timestamptz | có | 23:59:59 giờ Việt Nam của ngày cuối nhận hồ sơ |
| `status` | varchar(20) | | Xem state machine mục 2 |
| `submitted_at` | timestamptz | có | Lần gửi duyệt gần nhất |
| `reviewed_by_account_id` | uuid | có | FK `Account`, Admin đã xử lý |
| `reviewed_at` | timestamptz | có | Với tin đã đăng thì đây là lúc đăng, dùng để xếp mới nhất trước. Khôi phục tin không đổi cột này |
| `reject_reason` | varchar(500) | có | Phải có khi `REJECTED` (BR-014) |
| `created_at` | timestamptz | | |

- Index: `status, reviewed_at`
- Index: `company_id, created_at`

#### JobRequirement

Từng dòng yêu cầu của tin. AI đối chiếu CV với danh sách này (UC-07, UC-19).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `job_requirement_id` | uuid | | PK |
| `job_id` | uuid | | FK `Job` |
| `content` | varchar(300) | | Ví dụ "Đã làm ít nhất một dự án React" |
| `is_required` | boolean | | `true` là bắt buộc, `false` là ưu tiên |
| `sort_order` | smallint | | Thứ tự trong form |

### 3.3. CV và ứng tuyển

#### Cv

File không bao giờ bị ghi đè: tải bản mới là một dòng mới. Nhờ vậy hồ sơ chỉ cần trỏ vào dòng này là giữ đúng bản lúc nộp (BR-020).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `cv_id` | uuid | | PK |
| `account_id` | uuid | | FK `Account` |
| `name` | varchar(100) | | Tên do ứng viên đặt |
| `storage_key` | varchar(100) | | Tên ngẫu nhiên trong nơi lưu riêng tư, không phải link (BR-043) |
| `file_size` | integer | | Byte, tối đa 5 MB (BR-018) |
| `text_content` | text | có | Chữ tách từ PDF. Null nghĩa là CV scan, AI không đọc được |
| `uploaded_at` | timestamptz | | |
| `deleted_at` | timestamptz | có | Ứng viên đã xóa khỏi kho nhưng còn hồ sơ đang dùng |

Xóa CV (UC-10): chưa hồ sơ nào dùng thì xóa hẳn dòng và file, đã có hồ sơ dùng thì chỉ ghi `deleted_at`. Kho CV và giới hạn 5 bản chỉ tính dòng có `deleted_at` là null.

#### Application

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `application_id` | uuid | | PK |
| `job_id` | uuid | | FK `Job` |
| `candidate_account_id` | uuid | | FK `Account` |
| `cv_id` | uuid | có | FK `Cv`, đúng bản lúc nộp. Chỉ thành null sau khi hết hạn lưu (mục 4) |
| `cover_letter` | varchar(5000) | có | |
| `is_ai_allowed` | boolean | | Ứng viên có đồng ý dùng AI không (BR-034) |
| `ai_consent_version` | varchar(20) | | Phiên bản nội dung đồng ý đã hiện. Thời điểm chọn chính là `submitted_at` |
| `status` | varchar(20) | | Xem state machine mục 1 |
| `internal_note` | varchar(2000) | có | Ghi chú của Recruiter, không bao giờ trả cho ứng viên (UC-12/AC-3) |
| `submitted_at` | timestamptz | | |
| `status_changed_at` | timestamptz | | Lần chuyển trạng thái gần nhất, là mốc tính 90 ngày của BR-047 |

- Unique: `job_id, candidate_account_id` khi `status <> 'WITHDRAWN'`, để bấm nộp hai lần chỉ ra một hồ sơ (BR-019)
- Index: `job_id, submitted_at`
- Index: `candidate_account_id, submitted_at`

#### ApplicationStatusHistory

Mỗi lần chuyển trạng thái ghi một dòng, kể cả lúc nộp (BR-026). State machine không có vòng lặp nên một hồ sơ qua mỗi trạng thái nhiều nhất một lần.

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `application_id` | uuid | | PK, FK `Application` |
| `to_status` | varchar(20) | | PK |
| `from_status` | varchar(20) | có | Null ở dòng `SUBMITTED` |
| `changed_by_account_id` | uuid | | FK `Account`, luôn là người, không bao giờ là AI (BR-031) |
| `reason` | varchar(500) | có | Phải có khi Recruiter từ chối hoặc rút đề nghị |
| `changed_at` | timestamptz | | |

#### Interview

Mỗi vòng phỏng vấn một dòng. Đổi lịch thì sửa trên chính dòng đó (UC-16).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `interview_id` | uuid | | PK |
| `application_id` | uuid | | FK `Application` |
| `starts_at` | timestamptz | | |
| `mode` | varchar(20) | | `IN_PERSON`, `ONLINE` |
| `location` | varchar(300) | | Địa chỉ nếu `IN_PERSON`, link nếu `ONLINE` |
| `note` | varchar(1000) | có | Lời nhắn cho ứng viên |
| `status` | varchar(30) | | Xem state machine mục 6 |
| `reschedule_reason` | varchar(500) | có | Lý do ứng viên xin đổi lịch |
| `feedback` | varchar(2000) | có | Nhận xét nội bộ, không bao giờ trả cho ứng viên (UC-16/AC-2) |

#### Offer

Mỗi hồ sơ có nhiều nhất một đề nghị, vì `NO_AGREEMENT` không mở lại được (BR-025). Kết quả nằm ở `Application.status`, lý do nằm ở lịch sử (UC-17).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `application_id` | uuid | | PK, FK `Application` |
| `salary` | bigint | | VND mỗi tháng |
| `start_date` | date | | Ngày bắt đầu làm |
| `respond_by` | timestamptz | | 23:59:59 giờ Việt Nam của ngày cuối phản hồi |
| `message` | varchar(1000) | có | |
| `overdue_notified_at` | timestamptz | có | Đã nhắc quá hạn, để không nhắc lại lần nữa |

### 3.4. Thông báo, AI, nhật ký

#### Notification

Không có cột chứa câu chữ. FE ghép câu từ `type` và tên tin, nên dữ liệu nhạy cảm không có chỗ để lọt vào (BR-030, UC-18).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `notification_id` | uuid | | PK |
| `account_id` | uuid | | FK `Account`, người nhận |
| `role` | varchar(20) | | Vai trò cần dùng khi mở thông báo (UC-18/ALT-2) |
| `type` | varchar(40) | | Danh sách ở [UC-18](../api-contract/flow-3-application.md) |
| `job_id` | uuid | có | FK `Job` |
| `application_id` | uuid | có | FK `Application` |
| `created_at` | timestamptz | | |
| `read_at` | timestamptz | có | Null nghĩa là chưa đọc |

- Index: `account_id, created_at`

#### AiTask

Hàng đợi tác vụ AI, kết quả lưu ngay tại đây. Module AI chỉ ghi vào bảng này, không ghi vào `Application` (BR-031, BR-038, UC-19).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `ai_task_id` | uuid | | PK |
| `type` | varchar(40) | | P1 chỉ có `APPLICATION_SCREENING` |
| `application_id` | uuid | có | FK `Application`. Null với tác vụ P2 không gắn hồ sơ |
| `status` | varchar(20) | | Xem state machine mục 4 |
| `attempt_count` | smallint | | Tăng mỗi lần worker nhận việc. Đủ 4 lần (lần đầu và 3 lần thử lại, BR-038) mà vẫn lỗi thì `FAILED`. Bấm nút thử lại thì về 0 |
| `run_after` | timestamptz | | Chưa tới giờ này thì worker chưa nhận |
| `started_at` | timestamptz | có | `PROCESSING` quá 5 phút tính từ đây thì đưa về `QUEUED` |
| `error_code` | varchar(50) | có | Mã lỗi gần nhất, không chứa nội dung CV |
| `result` | jsonb | có | Đúng khuôn `result` ở [UC-19](../api-contract/flow-4-ai.md) |
| `created_at` | timestamptz | | |

- Unique: `application_id, type`, để một hồ sơ không bị phân tích hai lần
- Index: `status, run_after`

#### AccessLog

Ghi mỗi lần tải file CV và mỗi lần Admin mở chi tiết eKYC (BR-046).

| Cột | Kiểu | Null | Ý nghĩa |
|---|---|---|---|
| `access_log_id` | uuid | | PK |
| `account_id` | uuid | | FK `Account`, người xem |
| `resource_type` | varchar(30) | | `CV`, `IDENTITY_VERIFICATION` |
| `resource_id` | uuid | | Không đặt FK, vì nhật ký phải còn sau khi CV bị xóa |
| `accessed_at` | timestamptz | | |

- Index: `resource_type, resource_id`

## 4. Việc quét định kỳ

Một `BackgroundService` chạy vài phút một lần là đủ. Luật vẫn đúng khi nó chưa kịp chạy, vì API tự so `deadline` với giờ hiện tại (UC-08/AC-3).

| Việc | Điều kiện | Làm gì |
|---|---|---|
| Đóng tin quá hạn (BR-016) | `Job` đang `PUBLISHED` hoặc `HIDDEN`, `deadline` đã qua | Chuyển `CLOSED` |
| Nhắc đề nghị quá hạn (UC-17/ALT-3) | Hồ sơ còn `OFFERED`, `respond_by` đã qua, `overdue_notified_at` là null | Tạo thông báo cho hai bên, ghi `overdue_notified_at`. Không đổi trạng thái hồ sơ |
| Xóa bản CV hết hạn lưu (BR-047) | Hồ sơ đã kết thúc và `status_changed_at` quá 90 ngày | Xóa `AiTask` của hồ sơ, đặt `cv_id` thành null. Sau đó xóa dòng `Cv` và file nếu `deleted_at` có giá trị và không còn hồ sơ nào trỏ tới |

Việc thứ ba chưa có dữ liệu để chạy trước ngày thuyết trình, nên làm sau cùng.

## 5. Vì sao chọn như vậy

| Lựa chọn | Lý do |
|---|---|
| Hồ sơ trỏ thẳng vào `Cv`, không sao chép file | Nộp hồ sơ chỉ là một transaction trong database, không có bước chép file có thể lỗi giữa chừng |
| Học vấn, kinh nghiệm, dự án là `jsonb` | Chỉ chủ hồ sơ đọc và ghi, luôn cả cụm, không lọc theo từng dòng. Tách ra sẽ thêm ba bảng mà không UC nào cần |
| Kỹ năng là `text[]`, không có bảng `Skill` | Kỹ năng do người dùng gõ tự do và tìm gần đúng. Chỉ cần bảng riêng khi muốn có danh mục kỹ năng chuẩn |
| Có cột `is_salary_negotiable` | Hai cột lương null có thể là "chưa điền" hoặc "Thỏa thuận". BR-013 bắt phải phân biệt |
| eKYC mỗi lần gửi một dòng, doanh nghiệp sửa tại chỗ | eKYC cần giữ lịch sử duyệt. Doanh nghiệp là đối tượng lâu dài, tin đã trỏ vào |
| Đồng ý dùng AI nằm trong `Application` | Ở P1 chỉ hỏi lúc nộp hồ sơ. Khi có công cụ AI cho ứng viên (P2) mới cần bảng riêng |
| Ràng buộc trùng lặp đặt ở database | Hai request cùng lúc đều qua được bước kiểm tra trong code, chỉ unique index chặn được |

## 6. Bảng thêm ở P2

`Assessment` (UC-15), `AiConsent` (UC-20 đến UC-24), `MockInterview` (UC-24, giữ các câu đã trả lời), `KnowledgeChunk` (UC-25), `Report` (UC-29). Thiết kế khi bắt đầu P2 và bổ sung vào tài liệu này.

Bảng P1 cần bổ sung khi đó:

- `AiTask`: biết tác vụ của tài khoản nào để đếm lượt (BR-042), và của CV, tin nào để hiện lại kết quả cũ và xóa theo CV (UC-20/ALT-1, BR-047).
- `Job`: vector để tìm việc phù hợp (UC-23).
- Chỗ lưu Cover Letter nháp (UC-22).
