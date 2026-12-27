# API Flow 4: AI

Khuôn response, lỗi chung, kiểu dữ liệu: [quy-uoc-chung.md](quy-uoc-chung.md). P1 chỉ có UC-19.

| API | Việc | UC |
|---|---|---|
| `POST /api/v1/recruiter/applications/{applicationId}/ai-analysis/retry` | Chạy lại sau khi lỗi | UC-19 |

Kết quả nằm sẵn trong trường `aiAnalysis` của [chi tiết hồ sơ phía Recruiter](flow-3-application.md), không có API riêng để xem. Tác vụ được tạo tự động lúc nộp hồ sơ, không có nút chạy lần đầu. Ứng viên và Admin không xem được kết quả này (BR-045).

## UC-19: AI phân tích hồ sơ

```json
{
  "status": "SUCCEEDED",
  "result": {
    "summary": [
      {
        "text": "Đã làm giao diện cho một dự án web trong trường",
        "quote": "Quản lý thư viện: làm phần giao diện bằng React"
      }
    ],
    "requirements": [
      {
        "jobRequirementId": "...",
        "content": "Đã làm ít nhất một dự án React",
        "isRequired": true,
        "result": "EVIDENCE_FOUND",
        "comment": "Có một dự án dùng React",
        "quotes": ["Quản lý thư viện: làm phần giao diện bằng React"],
        "suggestedQuestion": null
      },
      {
        "jobRequirementId": "...",
        "content": "Biết dùng Docker",
        "isRequired": false,
        "result": "NOT_MENTIONED",
        "comment": null,
        "quotes": [],
        "suggestedQuestion": "Bạn đã từng dùng Docker trong dự án nào chưa?"
      }
    ],
    "hasSuspiciousContent": false
  }
}
```

FE chỉ cần nhìn `aiAnalysis.status`:

| `status` | Nghĩa | FE hiện |
|---|---|---|
| `NO_CONSENT` | Ứng viên không đồng ý dùng AI | "Hồ sơ không dùng AI". Không có nút nào, không coi là điểm trừ |
| `CV_UNREADABLE` | CV là ảnh scan | "Không đọc được chữ, vui lòng xem CV gốc" |
| `QUEUED` | Đang chờ tới lượt | Đang chờ |
| `PROCESSING` | Đang gọi LLM | Đang xử lý |
| `SUCCEEDED` | Xong | Nội dung `result` |
| `FAILED` | Hết lượt thử | Báo lỗi, nút "Thử lại" |

Hai giá trị đầu nghĩa là hồ sơ không có tác vụ AI. Bốn giá trị sau là trạng thái của tác vụ, theo [state machine](../business/state-machine.md) mục 4. `result` chỉ có khi `SUCCEEDED`, còn lại là `null`.

Dù `status` là gì, mọi nút sàng lọc vẫn dùng được (UC-14/ALT-1). Khi AI xong hoặc lỗi hẳn, Recruiter nhận thông báo `AI_ANALYSIS_DONE`, FE tải lại chi tiết hồ sơ.

**Đọc `result`**

- `summary`: tóm tắt kinh nghiệm, mỗi ý kèm một đoạn trích. Có thể rỗng nếu không ý nào có căn cứ.
- `requirements`: đủ mọi dòng yêu cầu của tin, đúng thứ tự trong tin.
- `requirements[].result` chỉ có ba giá trị (BR-033):

| Giá trị | Hiển thị | `quotes` | `suggestedQuestion` |
|---|---|---|---|
| `EVIDENCE_FOUND` | Có bằng chứng trong CV | Ít nhất 1 | Có thể `null` |
| `PARTIAL` | Có bằng chứng một phần | Ít nhất 1 | Có thể `null` |
| `NOT_MENTIONED` | CV chưa đề cập, nên hỏi thêm | Rỗng | Luôn có |

- `hasSuspiciousContent` là `true` thì hiện cờ "Có nội dung bất thường, nên kiểm tra CV gốc" (BR-036).
- Màn hình luôn ghi "Kết quả AI chỉ để tham khảo, người tuyển dụng quyết định" (BR-031).

**BE kiểm tra trước khi lưu**

1. Kết quả của LLM sai khuôn thì coi là lỗi, thử lại.
2. Tìm từng đoạn trích trong chữ gốc của CV, sau khi gộp khoảng trắng và chuẩn hóa Unicode về NFC ở cả hai phía. Chữ tách từ PDF hay xuống dòng giữa câu và viết dấu tiếng Việt theo kiểu khác.
3. Không tìm thấy thì bỏ đoạn trích. Ý tóm tắt mất đoạn trích thì bỏ cả ý. Yêu cầu không còn đoạn trích nào thì chuyển thành `NOT_MENTIONED` kèm câu hỏi (BR-032).

**Thử lại**

`POST /api/v1/recruiter/applications/{applicationId}/ai-analysis/retry` không có body, trả `202` với chi tiết hồ sơ, `aiAnalysis.status` là `QUEUED`. Chỉ dùng được khi đang `FAILED`, còn lại trả `INVALID_STATUS`.

Tác vụ này do hệ thống tạo, không ai bấm yêu cầu, nên không tính vào 20 lượt mỗi ngày của BR-042.
