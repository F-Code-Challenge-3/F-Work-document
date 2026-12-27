# F-Work Document

Nguồn sự thật chung của nhóm. F-Work phát triển theo **Document Driven Development**: tài liệu được duyệt trước, code làm theo sau.

## Đọc theo thứ tự nào

| Bước | Tài liệu | Ai cần đọc |
|---|---|---|
| 1 | [Tổng quan và phạm vi](overview/overview.md) | Tất cả |
| 2 | [Kiến thức cơ bản trước khi code](onboarding/kien-thuc-co-ban.md) | Tất cả, nhất là FE |
| 3 | [Danh mục Use Case](use-case/usecase-catalog.md) | Tất cả |
| 4 | [Business Rules](business/business-rules.md) | Tất cả |
| 5 | [State machine](business/state-machine.md) | Tất cả |
| 6 | [System Test](system-test/README.md) | Người làm và người kiểm tra chức năng |

## Cấu trúc thư mục

```text
F-Work-document/
├── overview/       Bài toán, vai trò, phạm vi, kế hoạch
├── onboarding/     Kiến thức cần biết trước khi code
├── business/       Business Rules (BR) và state machine
├── use-case/       Danh mục UC, mỗi UC một file, chia theo flow
├── system-test/    System Test (ST), mỗi flow một file
├── api-contract/   Hợp đồng API giữa FE và BE (chưa viết)
├── database/       ERD và từ điển dữ liệu (chưa viết)
├── screen/         Danh sách màn hình, link thiết kế (chưa viết)
└── report/         Bài phân tích và slide thuyết trình (chưa viết)
```

## Quy ước mã

| Mã | Nghĩa | Ví dụ |
|---|---|---|
| `BR-xxx` | Business Rule: luật hệ thống luôn phải tuân theo | `BR-007` |
| `UC-xx` | Use Case: người dùng làm một việc cụ thể | `UC-11` |
| `ST-xx-yy` | System Test: ca kiểm thử thứ `yy` của `UC-xx` | `ST-11-02` |
| `AC-x` | Acceptance Criteria: điều kiện nghiệm thu trong một UC | `UC-11/AC-2` |

Mã đã dùng thì **không đổi nghĩa và không đánh số lại**. Bỏ một rule thì ghi "Đã bỏ", rule mới lấy số tiếp theo.

## Quy trình làm một chức năng

1. Đọc UC, các BR được dẫn trong UC và các ST tương ứng.
2. FE và BE thống nhất API trong `api-contract/`.
3. Tạo issue trên GitHub, ghi mã UC vào tiêu đề.
4. Code, tự chạy các ST của UC đó.
5. Mở PR, ghi mã UC và kết quả ST.

Thấy tài liệu sai hoặc thiếu: **sửa tài liệu trước**, được duyệt rồi mới sửa code. Không âm thầm code khác tài liệu.
