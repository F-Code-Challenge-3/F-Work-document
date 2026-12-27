# State Machine

Bước chuyển không có trong tài liệu này là **không hợp lệ** (BR-021).

## 1. Hồ sơ ứng tuyển (Application)

```mermaid
stateDiagram-v2
  [*] --> SUBMITTED: Ứng viên nộp
  SUBMITTED --> SCREENING: Recruiter bắt đầu sàng lọc
  SCREENING --> ASSESSMENT: Recruiter giao bài đánh giá
  SCREENING --> INTERVIEW: Recruiter mời phỏng vấn
  ASSESSMENT --> INTERVIEW: Recruiter mời phỏng vấn
  INTERVIEW --> OFFERED: Recruiter gửi đề nghị
  OFFERED --> HIRED: Ứng viên chấp nhận
  OFFERED --> NO_AGREEMENT: Ứng viên từ chối hoặc Recruiter rút đề nghị
  HIRED --> [*]
  NO_AGREEMENT --> [*]
  REJECTED --> [*]
  WITHDRAWN --> [*]
```

Ngoài các bước trên sơ đồ:

| Từ | Sang | Ai làm |
|---|---|---|
| `SUBMITTED`, `SCREENING`, `ASSESSMENT`, `INTERVIEW` | `REJECTED` | Recruiter, có lý do |
| `SUBMITTED`, `SCREENING`, `ASSESSMENT`, `INTERVIEW` | `WITHDRAWN` | Ứng viên |

| Trạng thái | Ứng viên thấy |
|---|---|
| `SUBMITTED` | Đã nộp |
| `SCREENING` | Đang xem xét |
| `ASSESSMENT` | Cần làm bài đánh giá |
| `INTERVIEW` | Phỏng vấn |
| `OFFERED` | Có đề nghị nhận việc |
| `HIRED` | Đã nhận việc |
| `REJECTED` | Không phù hợp |
| `WITHDRAWN` | Đã rút hồ sơ |
| `NO_AGREEMENT` | Không đạt thỏa thuận |

AI và tác vụ nền **không** thực hiện bước chuyển nào trong bảng này (BR-031).

## 2. Tin tuyển dụng (Job)

```mermaid
stateDiagram-v2
  [*] --> DRAFT
  DRAFT --> PENDING_REVIEW: Recruiter gửi duyệt
  PENDING_REVIEW --> PUBLISHED: Admin duyệt
  PENDING_REVIEW --> REJECTED: Admin từ chối
  REJECTED --> PENDING_REVIEW: Recruiter sửa và gửi lại
  PUBLISHED --> CLOSED: Recruiter đóng hoặc quá hạn
  PUBLISHED --> HIDDEN: Admin ẩn hoặc tài khoản bị khóa
  HIDDEN --> PUBLISHED: Admin khôi phục, tin còn hạn
  HIDDEN --> CLOSED: Quá hạn
  CLOSED --> [*]
```

## 3. Xác minh (eKYC và doanh nghiệp)

Hai loại xác minh dùng chung một luồng.

```mermaid
stateDiagram-v2
  [*] --> NOT_SUBMITTED
  NOT_SUBMITTED --> PENDING: Người dùng gửi
  PENDING --> APPROVED: Admin duyệt
  PENDING --> REJECTED: Admin từ chối, có lý do
  REJECTED --> PENDING: Người dùng gửi lại
  APPROVED --> [*]
```

## 4. Tác vụ AI (AiTask)

```mermaid
stateDiagram-v2
  [*] --> QUEUED
  QUEUED --> PROCESSING: Worker nhận việc
  PROCESSING --> SUCCEEDED: Kết quả hợp lệ
  PROCESSING --> QUEUED: Lỗi tạm thời, còn lượt thử
  PROCESSING --> FAILED: Hết lượt thử hoặc lỗi không sửa được
  FAILED --> QUEUED: Người dùng bấm thử lại
  SUCCEEDED --> [*]
```

Tác vụ `PROCESSING` quá lâu do server khởi động lại sẽ được đưa về `QUEUED`.

## 5. Báo cáo vi phạm (Report)

`PENDING` → `DISMISSED` (Admin bỏ qua) hoặc `PENDING` → `ACTION_TAKEN` (Admin ẩn tin hoặc khóa tài khoản).
