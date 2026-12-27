# Tổng quan F-Work

## 1. Bài toán

F-Work là website tuyển dụng IT có AI hỗ trợ sàng lọc.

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

Đường đứt nét có nghĩa: AI hỏng thì quy trình tuyển dụng vẫn chạy bình thường.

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
- [x] Các BR có nhãn **[Đề xuất]**: leader duyệt ngày 28/12/2026.
- [ ] Phân công UC cho từng người FE.
- [ ] Người làm bài phân tích và slide.
