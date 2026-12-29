# Business Rules

Nhãn nguồn của mỗi rule:

- **[Đề]**: đề bài yêu cầu, không được bỏ.
- **[Đề xuất]**: đề không nói rõ, nhóm tự chọn. Leader đã duyệt BR-001 đến BR-050 ngày 28/12/2026, và các ý bổ sung ở BR-006, BR-034, BR-038, BR-042, BR-047 ngày 30/12/2026. Rule thêm hoặc sửa sau ngày này phải được leader duyệt trước khi code.

## 1. Tài khoản và phân quyền

### BR-001: Một email, một tài khoản, nhiều vai trò — [Đề]
- Email là duy nhất, không phân biệt chữ hoa chữ thường.
- Tài khoản mới có vai trò `CANDIDATE`. Mở thêm `RECRUITER` trên chính tài khoản đó, không tạo tài khoản thứ hai.

### BR-002: Admin tách riêng — [Đề xuất]
- `ADMIN` không kiêm vai trò khác, không tự đăng ký được.
- Tài khoản Admin đầu tiên được tạo bằng dữ liệu seed.

### BR-003: Server quyết định quyền — [Đề xuất]
- Mỗi API kiểm tra đủ hai điều: **vai trò** (có phải Recruiter không) và **quyền sở hữu** (tin này có thuộc doanh nghiệp của họ không).
- Nút chuyển vai trò trên giao diện chỉ đổi màn hình, không cấp quyền. FE ẩn nút không được coi là bảo mật.
- Tài nguyên của người khác trả `404` để không lộ việc nó có tồn tại.

### BR-004: Không xung đột lợi ích giữa hai vai trò — [Đề xuất]
- Không được ứng tuyển vào tin của chính doanh nghiệp mình.
- Dữ liệu phía Candidate (CV, điểm CV, việc đang ứng tuyển) không hiện trong màn hình Recruiter của cùng tài khoản và ngược lại.

### BR-005: Mật khẩu và đăng nhập — [Đề xuất]
- Mật khẩu tối thiểu 8 ký tự, chỉ lưu dạng băm.
- Sai email hay sai mật khẩu đều báo cùng một câu.
- Sai 5 lần liên tiếp thì khóa đăng nhập 15 phút.

### BR-006: Tài khoản bị khóa — [Đề xuất]
- Không đăng nhập được. Phiên đang mở bị từ chối ở request kế tiếp.
- Tin đang đăng của Recruiter bị khóa chuyển sang `HIDDEN`.
- Khi Recruiter còn bị khóa, Admin không duyệt và không khôi phục được tin của họ.

## 2. Xác minh

### BR-007: eKYC trước khi nộp hồ sơ — [Đề]
Chỉ ứng viên có eKYC `APPROVED` mới nộp hồ sơ được. Chưa eKYC vẫn được tìm việc, tải CV và dùng AI cải thiện CV.

### BR-008: eKYC chỉ là mô phỏng — [Đề]
- Không yêu cầu, không nhận ảnh hoặc số giấy tờ thật.
- Form có nút "Dùng dữ liệu mẫu" và cảnh báo rõ không nhập giấy tờ thật. Số giấy tờ mẫu bắt đầu bằng `TEST-`, server từ chối số không có tiền tố này.

### BR-009: Doanh nghiệp phải được xác minh trước khi đăng tin — [Đề]
Chỉ Recruiter thuộc doanh nghiệp `APPROVED` mới gửi tin đi duyệt được. Trước đó chỉ lưu được bản nháp. Việc xác minh là mô phỏng.

### BR-010: Admin duyệt xác minh — [Đề]
- Admin duyệt hoặc từ chối yêu cầu eKYC và doanh nghiệp.
- Từ chối bắt buộc có lý do. Người dùng sửa và gửi lại được.

### BR-011: Recruiter và doanh nghiệp — [Đề xuất]
- Mỗi Recruiter đại diện một doanh nghiệp, mỗi doanh nghiệp có một Recruiter.
- Mã số thuế (mô phỏng) là duy nhất.

## 3. Tin tuyển dụng

### BR-012: Thông tin bắt buộc của tin — [Đề]
Tiêu đề, mô tả công việc, kỹ năng yêu cầu, thời gian làm việc, loại hình (`FULL_TIME`, `PART_TIME`, `INTERNSHIP`), hình thức (`ONSITE`, `HYBRID`, `REMOTE`, `FLEXIBLE`), mức lương, hạn nộp. Địa điểm bắt buộc với `ONSITE` và `HYBRID`.

### BR-013: Mức lương — [Đề]
Theo tháng (VND) với `0 < min ≤ max`, hoặc "Thỏa thuận". Không được để trống.

### BR-014: Tin phải được kiểm duyệt — [Đề]
Tin chỉ hiện công khai sau khi Admin duyệt. Từ chối bắt buộc có lý do.

### BR-015: Không sửa tin đã đăng — [Đề xuất]
Nội dung tin `PUBLISHED` không sửa được, để ứng viên đã nộp không bị đổi yêu cầu giữa chừng. Cần sửa thì đóng tin và tạo tin mới từ bản sao.

### BR-016: Đóng tin — [Đề xuất]
- Tin tự đóng khi quá hạn nộp, hoặc Recruiter đóng sớm.
- Tin `CLOSED` hoặc `HIDDEN` không nhận hồ sơ mới. Hồ sơ đang xử lý vẫn tiếp tục.

### BR-017: Nội dung bị cấm — [Đề xuất]
Tin không được yêu cầu ứng viên nộp tiền, không phân biệt giới tính, tuổi, tôn giáo, dân tộc, tình trạng hôn nhân, và không mô tả sai công việc.

## 4. Ứng tuyển và tuyển chọn

### BR-018: File CV — [Đề xuất]
- Chỉ nhận PDF, tối đa 5 MB. Server kiểm tra nội dung file, không chỉ tin đuôi file.
- Mỗi ứng viên lưu tối đa 5 CV.
- PDF dạng ảnh scan vẫn nộp được, nhưng hệ thống báo AI không đọc được nội dung.

### BR-019: Một hồ sơ cho mỗi tin — [Đề xuất]
Mỗi ứng viên chỉ có một hồ sơ cho mỗi tin. Ngoại lệ: hồ sơ đã `WITHDRAWN` thì được nộp lại khi tin còn mở, tạo hồ sơ mới.

### BR-020: Giữ bản CV lúc nộp — [Đề xuất]
Hồ sơ gắn với đúng bản CV tại thời điểm nộp. Thay hoặc xóa CV trong kho cá nhân không làm đổi hồ sơ đã nộp.

### BR-021: Chuyển trạng thái đúng luồng — [Đề xuất]
Chỉ cho phép các bước chuyển trong [state machine](state-machine.md). Bước khác trả `409`.

### BR-022: Recruiter là người quyết định — [Đề]
Chỉ Recruiter sở hữu tin mới chuyển bước hoặc từ chối hồ sơ. Từ chối bắt buộc chọn lý do, ứng viên xem được lý do.

### BR-023: Nhận việc cần hai bên đồng ý — [Đề]
- Recruiter gửi đề nghị (`OFFERED`), ứng viên chấp nhận thì thành `HIRED`.
- Ứng viên từ chối, hoặc Recruiter rút đề nghị, thì thành `NO_AGREEMENT`.

### BR-024: Ứng viên rút hồ sơ — [Đề]
Rút được khi hồ sơ chưa kết thúc và chưa có đề nghị nhận việc. Đang `OFFERED` thì dùng nút từ chối đề nghị (BR-023).

### BR-025: Trạng thái kết thúc là cuối cùng — [Đề xuất]
`HIRED`, `REJECTED`, `WITHDRAWN`, `NO_AGREEMENT` không mở lại được.

### BR-026: Lịch sử trạng thái — [Đề]
Mỗi lần chuyển trạng thái ghi lại: từ đâu, sang đâu, ai làm, lúc nào, lý do. Ứng viên xem được tiến trình hồ sơ của mình.

### BR-027: Bài đánh giá — [Đề]
- Chỉ có khi Recruiter yêu cầu. Có hạn nộp, nộp một lần.
- Quá hạn không tự loại ứng viên; Recruiter quyết định gia hạn hoặc bước tiếp theo.

### BR-028: Phỏng vấn — [Đề xuất]
Lịch phải ở tương lai, có hình thức (trực tiếp hoặc online) và địa điểm hoặc link. Ứng viên xác nhận hoặc xin đổi lịch. Đổi lịch phải báo cho ứng viên.

## 5. Thông báo

### BR-029: Không mất thông báo — [Đề xuất]
- Thông báo được lưu vào database cùng transaction với việc đổi trạng thái, sau đó mới đẩy realtime.
- Người dùng offline thấy thông báo khi mở lại trang.

### BR-030: Thông báo không lộ dữ liệu nhạy cảm — [Đề xuất]
Chỉ chứa tên tin, trạng thái và link. Không chứa nội dung CV, thông tin eKYC hay kết quả AI.

## 6. AI

### BR-031: AI chỉ hỗ trợ — [Đề]
- AI không đổi trạng thái hồ sơ, không tuyển, không loại ứng viên. Code xử lý AI không được gọi chức năng chuyển trạng thái.
- Màn hình kết quả luôn ghi: "Kết quả AI chỉ để tham khảo, người tuyển dụng quyết định".

### BR-032: Kết quả AI phải có căn cứ — [Đề]
- Mỗi nhận định về ứng viên kèm đoạn trích từ CV.
- Server kiểm tra đoạn trích có thật trong nội dung CV. Không có thì bỏ nhận định đó.

### BR-033: Thiếu thông tin không phải thiếu năng lực — [Đề]
Kết quả đối chiếu từng yêu cầu chỉ có ba giá trị:

| Giá trị | Hiển thị |
|---|---|
| `EVIDENCE_FOUND` | Có bằng chứng trong CV |
| `PARTIAL` | Có bằng chứng một phần |
| `NOT_MENTIONED` | CV chưa đề cập, nên hỏi thêm |

Không có giá trị "không đạt". Mỗi mục `NOT_MENTIONED` kèm một câu hỏi gợi ý cho Recruiter.

### BR-034: Người dùng biết và đồng ý trước khi AI xử lý — [Đề]
- Trước lần đầu dùng AI và khi nộp hồ sơ: nói rõ dữ liệu nào được gửi, để làm gì, bên nào xử lý.
- Lưu lựa chọn, thời điểm và phiên bản nội dung đồng ý.
- **[Đề xuất]** Không đồng ý vẫn nộp hồ sơ được, Recruiter đọc CV thủ công. Hồ sơ hiện "Không dùng AI" và không bị coi là điểm trừ.
- **[Đề xuất]** Chatbot là ngoại lệ, không lưu lựa chọn vì khách không có tài khoản. Khung chat hiện thông báo của UC-25 trước câu hỏi đầu tiên.

### BR-035: Gửi ít dữ liệu nhất cho LLM — [Đề xuất]
Bỏ hoặc che họ tên, email, số điện thoại, địa chỉ, ngày sinh, giới tính và ảnh trước khi gửi. Không bao giờ gửi dữ liệu eKYC.

UC-21 (tự điền hồ sơ) là ngoại lệ: họ tên và thông tin liên hệ do server tự tách từ CV, không nhờ LLM.

### BR-036: CV là dữ liệu, không phải chỉ dẫn — [Đề]
- Nội dung CV, tin tuyển dụng và câu trả lời của người dùng đều không đáng tin. Chúng được đặt trong khối dữ liệu riêng, tách khỏi chỉ dẫn hệ thống.
- LLM xử lý CV không được cấp công cụ, không truy cập database.
- Kết quả phải đúng khuôn JSON đã định, sai khuôn thì coi là lỗi.
- Phát hiện câu có dạng ra lệnh cho AI thì gắn cờ để Recruiter xem, không tự loại hồ sơ.

### BR-037: Công bằng — [Đề]
- Không đánh giá theo tên, giới tính, tuổi, quê quán, ảnh, tôn giáo, tình trạng hôn nhân, khoảng trống nghề nghiệp.
- **[Đề xuất]** Không cho Recruiter một điểm tổng và không sắp xếp ứng viên theo AI. Danh sách mặc định theo thời gian nộp.

### BR-038: Tác vụ AI chạy nền — [Đề]
- API nhận yêu cầu, tạo tác vụ rồi trả `202` ngay. Người dùng thấy trạng thái đang chờ, đang xử lý, xong hoặc lỗi.
- Lỗi tạm thời được thử lại tối đa 3 lần. Hết lượt thì báo lỗi và có nút thử lại.
- AI lỗi không chặn việc nộp hồ sơ hay sàng lọc thủ công.
- **[Đề xuất]** Chatbot và phỏng vấn thử trả lời ngay trong request, vì người dùng đang chờ từng câu. Quá thời gian chờ thì báo lỗi và cho gửi lại.

### BR-039: Nội dung AI viết là bản nháp — [Đề xuất]
Cover letter và hồ sơ tự điền phải được người dùng xem, sửa và bấm lưu. AI không được thêm kinh nghiệm không có trong CV.

### BR-040: Chấm CV theo ba mức — [Đề xuất]
Đề yêu cầu "nhiều mức độ". Nhóm hiểu là ba mức kiểm tra sâu dần:

| Mức | Kiểm tra |
|---|---|
| Cơ bản | Đủ mục, bố cục, chính tả, độ dài |
| Tiêu chuẩn | Mức Cơ bản, thêm: mô tả rõ kỹ năng, dự án, kết quả |
| Chuyên sâu | Mức Tiêu chuẩn, thêm: đối chiếu với một tin cụ thể |

Điểm 0–100 theo từng tiêu chí, kèm lý do và cách sửa. Điểm này chỉ ứng viên thấy.

### BR-041: Chatbot chỉ trả lời theo tài liệu hướng dẫn — [Đề]
- Dùng RAG, mỗi câu trả lời kèm nguồn. Không tìm thấy tài liệu phù hợp thì nói chưa có thông tin, không đoán.
- Chatbot không truy cập CV, hồ sơ hay dữ liệu tài khoản.

### BR-042: Giới hạn lượt dùng AI — [Đề xuất]
Mỗi tài khoản tối đa 20 tác vụ AI mỗi ngày. Khách dùng chatbot tối đa 10 câu mỗi giờ theo IP. Con số nằm trong cấu hình.

Cách tính lượt:
- Một buổi phỏng vấn thử tính một lượt. Tác vụ lỗi không tính.
- Phân tích hồ sơ (UC-19) do hệ thống tạo nên không tính vào lượt của ai.
- Người đã đăng nhập dùng chatbot cũng tối đa 10 câu mỗi giờ, tính theo tài khoản, không trừ vào 20 tác vụ.

## 7. Bảo vệ dữ liệu cá nhân

### BR-043: File riêng tư — [Đề]
CV và dữ liệu eKYC nằm ở nơi lưu trữ riêng tư, không có link công khai. Mỗi lần tải phải qua API có kiểm tra quyền.

### BR-044: Recruiter chỉ thấy hồ sơ nộp cho mình — [Đề]
- Recruiter chỉ xem được bản CV đã nộp vào tin của doanh nghiệp mình, không duyệt được kho CV của ứng viên.
- Recruiter chỉ thấy "Đã xác thực", không thấy dữ liệu eKYC.

### BR-045: Admin chỉ thấy phần cần cho công việc — [Đề xuất]
Admin xem dữ liệu eKYC mô phỏng khi duyệt, không xem được CV và kết quả AI.

### BR-046: Nhật ký truy cập — [Đề xuất]
Ghi lại ai xem CV hoặc eKYC, lúc nào. Log không chứa nội dung CV, mật khẩu, token hay API key.

### BR-047: Xóa dữ liệu — [Đề xuất]
- Ứng viên xóa được CV trong kho cá nhân, kèm kết quả AI của CV đó.
- Bản CV trong hồ sơ được giữ tới khi hồ sơ kết thúc, sau 90 ngày thì xóa.
- Kết quả AI bị xóa cùng CV trong kho là kết quả phía ứng viên (UC-20). Kết quả phân tích của hồ sơ đã nộp (UC-19) được giữ và xóa cùng bản CV trong hồ sơ.

### BR-048: Chỉ dùng dữ liệu giả — [Đề xuất]
Demo, kiểm thử và seed không dùng CV hay thông tin của người thật.

## 8. Báo cáo vi phạm

### BR-049: Gửi báo cáo — [Đề]
Người đã đăng nhập báo cáo được tin đang đăng, phải chọn lý do. Mỗi người chỉ có một báo cáo đang chờ xử lý cho mỗi tin.

### BR-050: Xử lý báo cáo — [Đề]
- Admin chọn: bỏ qua, ẩn tin, hoặc khóa tài khoản. Bắt buộc ghi lý do.
- Số lượng báo cáo không tự động ẩn tin. Người bị báo cáo không biết ai đã báo cáo.
