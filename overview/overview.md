# Tổng quan F-Work

## 1. Bài toán

F-Work là website tuyển dụng IT có AI hỗ trợ sàng lọc. Đề gốc của ban tổ chức: [de-bai.md](de-bai.md), đối chiếu từng yêu cầu ở mục 9.

- **Ứng viên** khó nắm rõ công việc, yêu cầu và thù lao trước khi ứng tuyển.
- **Nhà tuyển dụng** mất nhiều thời gian đọc và so sánh hồ sơ.
- Hai bên cần một nơi để tìm thấy nhau, hiểu yêu cầu và theo dõi quá trình tuyển chọn minh bạch.

## 2. Vai trò

| Vai trò | Mã | Việc chính |
|---|---|---|
| Khách | (chưa đăng nhập) | Xem và tìm tin, đăng ký, hỏi chatbot |
| Ứng viên | `CANDIDATE` | Xác thực eKYC, quản lý CV, ứng tuyển, theo dõi hồ sơ, dùng AI cải thiện CV |
| Nhà tuyển dụng | `RECRUITER` | Xác minh doanh nghiệp, đăng tin, sàng lọc, phỏng vấn, đề nghị nhận việc |
| Quản trị viên | `ADMIN` | Quản lý tài khoản, duyệt xác minh, kiểm duyệt tin, xử lý báo cáo |

Một tài khoản có thể vừa là `CANDIDATE` vừa là `RECRUITER`.

## 3. Luồng chính

```mermaid
flowchart LR
  A[Ứng viên eKYC] --> D[Ứng viên nộp CV]
  B[Xác minh doanh nghiệp] --> C[Đăng tin, Admin duyệt] --> D
  D --> E[AI phân tích nền]
  D --> F[Recruiter sàng lọc]
  E -. tham khảo .-> F
  F --> G[Bài đánh giá nếu cần] --> H[Phỏng vấn]
  F --> H
  H --> I[Đề nghị nhận việc] --> J[Hai bên chốt kết quả]
```

Đường đứt nét có nghĩa: AI hỏng thì quy trình tuyển dụng vẫn chạy bình thường. AI chỉ chạy khi ứng viên đồng ý (BR-034).

Hồ sơ kết thúc theo một trong bốn cách: nhận việc (`HIRED`), bị từ chối (`REJECTED`), ứng viên rút (`WITHDRAWN`), không đạt thỏa thuận (`NO_AGREEMENT`). Chi tiết ở [state machine](../business/state-machine.md).

## 4. Mốc thời gian

Mốc của ban tổ chức, có thể thay đổi, theo dõi trên Discord.

| Ngày | Sự kiện |
|---|---|
| 30/12/2026 | Mở form đăng ký thuyết trình thử và chính thức |
| **13/01/2027** | **Hạn nộp sản phẩm lần 1** |
| 16–17/01/2027 | Thuyết trình thử |
| **20/01/2027** | **Hạn nộp sản phẩm lần 2 (bản hoàn chỉnh)** |
| 24–25/01/2027 | Thuyết trình chính thức |
| 26/01/2027 | Gửi mail kết quả |

## 5. Kế hoạch nội bộ (đề xuất)

| Thời gian | Backend + AI (Bảo, Thư) | Frontend (Hiền, Khải, Ngọc Anh) |
|---|---|---|
| 28–30/12 | Duyệt tài liệu, ERD, API contract đợt 1, dựng khung BE và FE kèm một màn hình mẫu | Chạy được project, tạo PR đầu tiên, làm trang tĩnh: đăng nhập, đăng ký, danh sách tin |
| 31/12–03/01 | Đăng nhập, phân quyền, xác minh, tin tuyển dụng | Các màn hình P1 còn lại, dùng dữ liệu giả theo API contract |
| 04–09/01 | Ứng tuyển, thông báo, hàng đợi AI, phân tích hồ sơ | Thay dữ liệu giả bằng API thật, hoàn thiện trang ứng tuyển và sàng lọc |
| 10–12/01 | Sửa lỗi, deploy, chạy ST | Sửa lỗi, chạy ST |
| **13/01** | **Nộp lần 1: xong giai đoạn P1** | |
| 14–18/01 | Chatbot RAG, AI cho ứng viên, phần P2 còn lại | Màn hình P2, chỉnh giao diện |
| 19/01 | Khóa tính năng, chỉ sửa lỗi | Khóa tính năng, chỉ sửa lỗi |
| **20/01** | **Nộp lần 2** | |

**Bài phân tích và slide** (đề bắt buộc, chưa có người phụ trách), làm song song với code:

| Hạn đề xuất | Việc |
|---|---|
| 03/01 | Chốt người viết và dàn ý theo bảng "Phần phân tích" ở mục 9 |
| 12/01 | Bản nháp bài phân tích, cả nhóm đọc lại |
| 15/01 | Slide và kịch bản demo cho buổi thuyết trình thử 16–17/01 |
| 23/01 | Bản cuối, đã sửa theo góp ý của buổi thử |

## 6. Phạm vi

- **P1 (trước 13/01):** luồng chính ở mục 3 chạy trọn vẹn, có AI phân tích hồ sơ.
- **P2 (trước 20/01):** bài đánh giá, chatbot RAG, AI cho ứng viên, quản lý tài khoản, báo cáo vi phạm.
- **P3 (chỉ làm khi dư thời gian):** AI tạo và phân tích bài đánh giá.

Mã giai đoạn của từng UC nằm trong [danh mục Use Case](../use-case/usecase-catalog.md).

**Nếu trễ tiến độ**, thu gọn theo thứ tự: UC-30 → UC-24 (phỏng vấn thử, giữ bản hỏi đáp một lượt) → UC-23 (gợi ý việc, thay bằng lọc theo kỹ năng) → UC-15 (bài đánh giá, chỉ còn câu hỏi tự luận). Ngoại trừ UC-30, đề bài đều nhắc tới các chức năng này nên chỉ **làm đơn giản hơn**, không bỏ hẳn.

**Không làm:** ứng dụng di động, thanh toán, chat trực tiếp giữa hai bên, họp video trong hệ thống, eKYC bằng giấy tờ thật.

## 7. Công nghệ

| Phần | Lựa chọn |
|---|---|
| Frontend | React + Vite, JavaScript |
| Backend | ASP.NET Core Web API (.NET 10), EF Core, LINQ, DI |
| Database | PostgreSQL, extension `pgvector` cho RAG |
| Realtime | SignalR |
| Tác vụ AI | `BackgroundService` đọc hàng đợi lưu trong PostgreSQL |
| LLM | **Chưa chốt** nhà cung cấp |

## 8. Việc cần nhóm chốt

- [ ] Nhà cung cấp LLM, ai giữ API key, giới hạn chi phí.
- [ ] Nơi deploy FE, BE, PostgreSQL và nơi lưu file CV.
- [x] Các BR có nhãn **[Đề xuất]**: leader duyệt ngày 28/12/2026, các ý bổ sung ngày 30/12/2026.
- [ ] Phân công UC cho từng người FE.
- [ ] Người làm bài phân tích và slide (hạn ở mục 5).
- [ ] Hỏi ban tổ chức: bài phân tích nộp cùng sản phẩm ngày 13/01 hay chỉ trình bày.

## 9. Đối chiếu với đề bài

### Phần sản phẩm

| Đề yêu cầu | Nằm ở |
|---|---|
| Ba vai trò, một email có thể vừa là Candidate vừa là Recruiter | UC-01, UC-02, UC-05, UC-06 |
| eKYC trước khi nộp hồ sơ, xác minh doanh nghiệp trước khi đăng tin | UC-04, UC-05, UC-26 |
| Tin nêu rõ công việc, kỹ năng, thời gian, loại hình, hình thức, lương | UC-07, UC-09, BR-012, BR-013 |
| Ứng tuyển, sàng lọc, phỏng vấn, ghi nhận kết quả | UC-10, UC-11, UC-13, UC-14, UC-16, UC-17 |
| Bài đánh giá nếu được yêu cầu | UC-15 |
| Theo dõi tiến trình, thông báo trạng thái | UC-12, UC-18 |
| Admin quản lý tài khoản, kiểm duyệt tin, xử lý vi phạm | UC-27, UC-28, UC-29 |
| AI cho Recruiter: đối chiếu, tóm tắt, điều cần hỏi thêm | UC-19 |
| AI cho ứng viên: chấm CV, tự điền hồ sơ, Cover Letter, gợi ý việc, phỏng vấn thử | UC-20 đến UC-24 |
| Chatbot RAG trên tài liệu hướng dẫn | UC-25 |
| AI có căn cứ, chỉ hỗ trợ, người dùng biết dữ liệu được AI xử lý | BR-031 đến BR-034 |
| Tùy chọn: AI tạo và phân tích bài đánh giá | UC-30 |

### Phần phân tích

Bài viết nằm trong `report/`. Mỗi câu hỏi của đề là một mục, lấy ý từ tài liệu đã có:

| Đề hỏi | Lấy ý từ |
|---|---|
| Mô hình client - server, đường đi của một CV từ lúc tải lên tới khi Recruiter xem kết quả | UC-10, UC-11, UC-19, [ERD](../database/erd.md) mục 3.3 và 3.4, `ARCHITECTURE.md` của F-Work-be |
| Phân quyền khi một tài khoản có hai vai trò | BR-001, BR-003, BR-004, UC-06, [quy ước API](../api-contract/quy-uoc-chung.md) mục 1 |
| Bảo vệ dữ liệu cá nhân trong CV và eKYC | BR-008, BR-035, BR-043 đến BR-048 |
| Tích hợp LLM và RAG | BR-032, BR-035, BR-036, BR-041, UC-19, UC-25 |
| Xử lý tác vụ AI mất nhiều thời gian | BR-038, [state machine](../business/state-machine.md) mục 4 |
| Thông báo trạng thái hồ sơ | BR-029, BR-030, UC-18, [API flow 3](../api-contract/flow-3-application.md) |
| Rủi ro: AI trả lời sai, thiếu công bằng, bị chèn chỉ dẫn trong CV | BR-032, BR-033, BR-036, BR-037, kết quả chạy ST-19-01 đến ST-19-06 |
