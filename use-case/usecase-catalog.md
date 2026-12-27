# Danh mục Use Case

- **P1**: xong trước 13/01/2027. **P2**: xong trước 20/01/2027. **P3**: chỉ làm khi dư thời gian.
- Mẫu để viết UC mới: [template-UC.md](template-UC.md).
- Người phụ trách và tiến độ theo dõi trên GitHub Issues, không ghi ở đây.

## Flow 1 — Tài khoản và xác minh

| Mã | Use Case | Actor | Giai đoạn |
|---|---|---|---|
| [UC-01](flow-1-account/UC-01-dang-ky.md) | Đăng ký tài khoản | Khách | P1 |
| [UC-02](flow-1-account/UC-02-dang-nhap.md) | Đăng nhập và đăng xuất | Khách, người dùng | P1 |
| [UC-03](flow-1-account/UC-03-ho-so-ca-nhan.md) | Quản lý hồ sơ cá nhân | Candidate | P1 |
| [UC-04](flow-1-account/UC-04-ekyc.md) | Xác thực danh tính (eKYC mô phỏng) | Candidate | P1 |
| [UC-05](flow-1-account/UC-05-xac-minh-doanh-nghiep.md) | Mở vai trò Recruiter và xác minh doanh nghiệp | Candidate, Recruiter | P1 |
| [UC-06](flow-1-account/UC-06-chuyen-vai-tro.md) | Chuyển vai trò | Người có hai vai trò | P1 |

## Flow 2 — Tin tuyển dụng

| Mã | Use Case | Actor | Giai đoạn |
|---|---|---|---|
| [UC-07](flow-2-job/UC-07-tao-tin.md) | Tạo tin và gửi duyệt | Recruiter | P1 |
| [UC-08](flow-2-job/UC-08-quan-ly-tin.md) | Quản lý tin của doanh nghiệp | Recruiter | P1 |
| [UC-09](flow-2-job/UC-09-tim-viec.md) | Tìm và xem tin | Khách, Candidate | P1 |

## Flow 3 — Ứng tuyển và tuyển chọn

| Mã | Use Case | Actor | Giai đoạn |
|---|---|---|---|
| [UC-10](flow-3-application/UC-10-quan-ly-cv.md) | Tải lên và quản lý CV | Candidate | P1 |
| [UC-11](flow-3-application/UC-11-nop-ho-so.md) | Nộp hồ sơ ứng tuyển | Candidate | P1 |
| [UC-12](flow-3-application/UC-12-theo-doi-ho-so.md) | Theo dõi hồ sơ | Candidate | P1 |
| [UC-13](flow-3-application/UC-13-rut-ho-so.md) | Rút hồ sơ | Candidate | P1 |
| [UC-14](flow-3-application/UC-14-sang-loc.md) | Xem và sàng lọc hồ sơ | Recruiter | P1 |
| [UC-15](flow-3-application/UC-15-bai-danh-gia.md) | Giao và làm bài đánh giá | Recruiter, Candidate | P2 |
| [UC-16](flow-3-application/UC-16-phong-van.md) | Lên lịch và ghi nhận phỏng vấn | Recruiter, Candidate | P1 |
| [UC-17](flow-3-application/UC-17-de-nghi-nhan-viec.md) | Đề nghị nhận việc và chốt kết quả | Recruiter, Candidate | P1 |
| [UC-18](flow-3-application/UC-18-thong-bao.md) | Nhận thông báo | Người dùng | P1 |

## Flow 4 — AI

| Mã | Use Case | Actor | Giai đoạn |
|---|---|---|---|
| [UC-19](flow-4-ai/UC-19-phan-tich-ho-so.md) | AI phân tích hồ sơ theo tin | Recruiter | P1 |
| [UC-20](flow-4-ai/UC-20-cham-cv.md) | AI góp ý và chấm điểm CV | Candidate | P2 |
| [UC-21](flow-4-ai/UC-21-tu-dien-ho-so.md) | AI tự điền hồ sơ từ CV | Candidate | P2 |
| [UC-22](flow-4-ai/UC-22-cover-letter.md) | AI hỗ trợ viết Cover Letter | Candidate | P2 |
| [UC-23](flow-4-ai/UC-23-goi-y-viec.md) | AI gợi ý việc làm | Candidate | P2 |
| [UC-24](flow-4-ai/UC-24-phong-van-thu.md) | AI luyện phỏng vấn thử | Candidate | P2 |
| [UC-25](flow-4-ai/UC-25-chatbot.md) | Chatbot hướng dẫn (RAG) | Tất cả | P2 |

## Flow 5 — Quản trị

| Mã | Use Case | Actor | Giai đoạn |
|---|---|---|---|
| [UC-26](flow-5-admin/UC-26-duyet-xac-minh.md) | Duyệt eKYC và doanh nghiệp | Admin | P1 |
| [UC-27](flow-5-admin/UC-27-kiem-duyet-tin.md) | Kiểm duyệt tin | Admin | P1 |
| [UC-28](flow-5-admin/UC-28-quan-ly-tai-khoan.md) | Quản lý tài khoản | Admin | P2 |
| [UC-29](flow-5-admin/UC-29-bao-cao-vi-pham.md) | Báo cáo và xử lý vi phạm | Người dùng, Admin | P2 |

## Để sau

| Mã | Use Case | Actor | Giai đoạn |
|---|---|---|---|
| UC-30 | AI tạo và phân tích bài đánh giá (chưa viết chi tiết) | Recruiter | P3 |
