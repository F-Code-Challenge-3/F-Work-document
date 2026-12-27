# Kiến thức cơ bản trước khi code

Dành cho cả nhóm, nhất là bạn chưa từng làm web. **Không cần đọc hết rồi mới làm.** Trước khi bắt đầu chỉ cần đọc mục 1.3, 1.4, 1.11 và phần 3. Các mục khác mở ra khi cần tới.

**Mục lục:** [1. Git và GitHub](#1-git-và-github) · [2. Web hoạt động thế nào](#2-web-hoạt-động-thế-nào) · [3. Tổ chức F-Work-fe](#3-tổ-chức-f-work-fe) · [4. FE vừa làm vừa học](#4-fe-vừa-làm-vừa-học) · [5. Khi bị kẹt](#5-khi-bị-kẹt)

---

## 1. Git và GitHub

### 1.1. Các từ cần hiểu

| Từ | Nghĩa |
|---|---|
| **Git** | Công cụ trên máy, lưu lịch sử thay đổi của code |
| **GitHub** | Trang web chứa bản chung của code để cả nhóm làm việc |
| **Repository (repo)** | Thư mục dự án được Git theo dõi |
| **Commit** | Một lần lưu thay đổi, kèm lời mô tả |
| **Branch** | Một nhánh làm việc riêng, không ảnh hưởng người khác |
| **Push** | Đưa commit từ máy mình lên GitHub |
| **Pull** | Lấy code mới từ GitHub về máy và gộp vào nhánh đang đứng |
| **Issue** | Một việc cần làm hoặc một lỗi, ghi trên GitHub |
| **Pull Request (PR)** | Đề nghị gộp branch của mình vào nhánh chung, để người khác xem trước |
| **Merge** | Gộp hai nhánh lại |
| **Conflict** | Hai người sửa cùng một chỗ, Git cần người chọn giữ bản nào |

Đường đi của một thay đổi:

```text
Sửa file  →  git add  →  git commit  →  git push  →  Pull Request  →  Merge vào dev
(máy mình)   (chọn file)  (lưu trên máy)  (lên GitHub)  (nhờ xem)       (code chung)
```

### 1.2. Nhóm dùng nhánh nào

| Nhánh | Dùng để |
|---|---|
| `main` | Bản ổn định để nộp và demo. Chỉ leader gộp từ `dev` |
| `dev` | Code chung mới nhất. Mọi PR đều nhắm vào đây |
| `feat/...`, `fix/...` | Nhánh riêng của bạn cho một việc |

**Không commit thẳng vào `main` hoặc `dev`.**

Riêng repo `F-Work-document` chỉ có `main`: tạo branch từ `main` và mở PR vào `main`. Các lệnh có `dev` bên dưới thì thay bằng `main`.

### 1.3. Cài đặt lần đầu

1. Cài [Git](https://git-scm.com) và [VS Code](https://code.visualstudio.com), tạo tài khoản GitHub, chấp nhận lời mời vào repo.
2. Khai báo tên và email (dùng đúng email của tài khoản GitHub):

```bash
git config --global user.name "Tên của bạn"
git config --global user.email "email-github-cua-ban"
```

3. Tải repo về. Lấy link ở nút **Code** màu xanh trên GitHub:

```bash
git clone <link-repo>
cd <ten-thu-muc-repo>
git switch dev
```

Lần push đầu tiên, trình duyệt sẽ mở ra để đăng nhập GitHub.

### 1.4. Quy trình làm một việc, từ đầu tới cuối

**Bước 1: Nhận issue.** Mở issue trên GitHub, tự gán mình vào mục *Assignees*. Đọc UC được ghi trong issue.

**Bước 2: Lấy code mới nhất rồi tạo branch.**

```bash
git switch dev
git pull
git switch -c feat/12-login-page
```

Tên branch: `loại/số-issue-mô-tả-ngắn`, chữ thường, không dấu, nối bằng dấu `-`.

**Bước 3: Code, và commit từng phần nhỏ.**

```bash
git status                         # xem file nào đã đổi
git diff                           # xem đổi những gì
git add src/features/auth          # chọn đúng phần muốn lưu
git commit -m "feat(auth): add login form"
```

Nên commit mỗi khi xong một phần chạy được, đừng gom cả ngày vào một commit. Hạn chế `git add .` vì dễ đưa nhầm file; nếu dùng, luôn xem `git status` trước khi commit.

**Bước 4: Đưa lên GitHub.**

```bash
git push -u origin feat/12-login-page   # lần đầu của branch
git push                                # các lần sau
```

**Bước 5: Tạo Pull Request.**

1. Mở repo trên GitHub, bấm **Compare & pull request**.
2. Kiểm tra: **base** là `dev`, **compare** là branch của bạn. Sai base là lỗi hay gặp nhất.
3. Điền theo mẫu có sẵn **bằng tiếng Anh** (cả tiêu đề và mô tả), thêm ảnh chụp màn hình nếu là giao diện.
4. Chọn người review, bấm **Create pull request**.

**Bước 6: Sửa theo góp ý.** Sửa tiếp trên branch đó, commit, `git push`. PR tự cập nhật, không tạo PR mới.

**Bước 7: Sau khi merge.** Bấm **Delete branch** trên GitHub, rồi trên máy:

```bash
git switch dev
git pull
git branch -d feat/12-login-page
```

### 1.5. Viết commit message

Khuôn: `loại(phạm vi): mô tả ngắn bằng tiếng Anh`

| Loại | Dùng khi | Ví dụ |
|---|---|---|
| `feat` | Thêm chức năng | `feat(jobs): add salary filter` |
| `fix` | Sửa lỗi | `fix(auth): show error when password is wrong` |
| `docs` | Sửa tài liệu | `docs: update UC-11` |
| `style` | Chỉnh định dạng code, không đổi cách chạy | `style(jobs): format job card` |
| `refactor` | Viết lại code, không đổi chức năng | `refactor(cv): split upload form` |
| `test` | Thêm hoặc sửa test | `test(jobs): add salary validation test` |
| `chore` | Việc lặt vặt, cấu hình | `chore: update dependencies` |

Tránh: `update`, `fix bug`, `abc`, `xong rồi`. Đọc lại sau một tuần sẽ không ai hiểu.

### 1.6. Viết issue

Mỗi issue là một việc làm xong trong khoảng một ngày. Việc lớn thì tách ra.

```markdown
Tiêu đề: [UC-02] Trang đăng nhập

## Cần làm
- Form email và mật khẩu
- Gọi API đăng nhập, chuyển trang theo vai trò
- Hiện lỗi khi sai thông tin

## Xong khi
- UC-02/AC-1 và AC-2 đạt
- Chạy đạt ST-02-01

## Tài liệu
- UC-02, BR-005
```

Báo lỗi thì ghi: các bước để gặp lỗi, kết quả mong đợi, kết quả thực tế, ảnh chụp.

Ghi `Closes #12` trong mô tả PR để GitHub liên kết issue. GitHub chỉ tự đóng issue khi PR được gộp vào **nhánh mặc định** của repo, nên leader đặt `dev` làm nhánh mặc định.

### 1.7. Review PR của người khác

- Tải branch về chạy thử nếu là chức năng quan trọng.
- Kiểm tra: đúng UC và BR chưa, có lộ mật khẩu hay key không, có sửa file không liên quan không.
- Góp ý vào code, không vào người. Nói rõ chỗ nào **bắt buộc sửa**, chỗ nào chỉ là gợi ý.
- Repo `F-Work-fe` và `F-Work-be`: người tạo PR được tự merge, nhưng nên nhờ review khi chưa chắc. Repo `F-Work-document` cần ít nhất một người duyệt. PR nên dưới khoảng 300 dòng để dễ xem.
- Review trong ngày, đừng để bạn mình phải chờ.

### 1.8. Cập nhật branch khi `dev` đã thay đổi

Làm mỗi sáng và trước khi tạo PR:

```bash
git switch dev
git pull
git switch feat/12-login-page
git merge dev
```

### 1.9. Xử lý conflict

Git báo `CONFLICT` và đánh dấu trong file:

```text
<<<<<<< HEAD
<button>Đăng nhập</button>        ← bản của bạn
=======
<button>Vào hệ thống</button>     ← bản từ dev
>>>>>>> dev
```

1. Mở file trong VS Code, chọn giữ bản nào hoặc kết hợp cả hai.
2. Xóa hết các dòng `<<<<<<<`, `=======`, `>>>>>>>`.
3. Chạy thử lại chương trình.
4. Lưu kết quả:

```bash
git add <file-vừa-sửa>
git commit
```

Nếu Git mở trình soạn thảo để nhập message, lưu và đóng là xong. Rối quá thì `git merge --abort` để quay về trước khi merge.

Không chắc đoạn code của người khác dùng để làm gì thì **hỏi họ**, đừng tự xóa.

### 1.10. Lỡ tay thì làm sao

| Tình huống | Cách xử lý |
|---|---|
| Lỡ `git add` nhầm file | `git restore --staged <file>` |
| Viết sai message, **chưa push** | `git commit --amend -m "message mới"` |
| Muốn bỏ commit cuối nhưng giữ code, **chưa push** | `git reset --soft HEAD~1` |
| Commit nhầm vào `dev`, **chưa push** | `git switch -c feat/ten-moi` để giữ commit ở branch mới, rồi báo leader giúp đưa `dev` về đúng |
| Commit đã push bị sai | `git revert <mã-commit>` để tạo commit đảo ngược |
| Cần đổi branch khi đang làm dở | `git stash -u`, đổi branch, khi quay lại thì `git stash pop` |
| Muốn bỏ hết thay đổi ở một file | `git restore <file>`. **Mất hẳn, không lấy lại được** |

### 1.11. Những điều không được làm

1. Không dùng `git push --force` hoặc `git reset --hard` khi chưa hỏi leader. Hai lệnh này có thể làm mất code.
2. Không commit file `.env`, mật khẩu, API key, CV hay giấy tờ của người thật.
3. Không commit `node_modules/`, `dist/`, `bin/`, `obj/`.
4. Không merge PR khi chưa tự chạy thử và kiểm tra theo mẫu PR.

**Lỡ push API key hoặc mật khẩu:** báo leader ngay để **hủy key và tạo key mới**. Xóa file rồi commit lại không đủ, vì key vẫn nằm trong lịch sử.

### 1.12. PR đầu tiên

Làm ngay trên việc thật, không cần bài tập riêng:

- [ ] Clone repo, chạy được project trên máy.
- [ ] Nhận issue đầu tiên, tạo branch, sửa một phần nhỏ, commit, push.
- [ ] Tạo PR vào `dev` **trong ngày đầu**, kể cả khi mới xong một phần nhỏ. Bảo hoặc Thư review.
- [ ] Merge, xóa branch, cập nhật `dev` trên máy.

Lần đầu gặp conflict: gọi leader làm cùng, đừng tự xử lý một mình.

---

## 2. Web hoạt động thế nào

### 2.1. Client và server

```text
Trình duyệt (F-Work-fe)  ──request──►  Server (F-Work-be)  ──►  PostgreSQL
                         ◄─response──                       ◄──
```

- **Frontend (FE)** chạy trên máy người dùng: hiện giao diện, nhận thao tác. Người dùng xem và sửa được code FE.
- **Backend (BE)** chạy trên server: kiểm tra quyền, xử lý luật, đọc ghi database.
- Vì vậy FE kiểm tra dữ liệu để **tiện cho người dùng**, BE kiểm tra lại để **an toàn**.

### 2.2. API, HTTP và JSON

FE nói chuyện với BE qua API:

| Method | Dùng để |
|---|---|
| `GET` | Lấy dữ liệu |
| `POST` | Tạo mới hoặc thực hiện một hành động |
| `PUT` / `PATCH` | Cập nhật |
| `DELETE` | Xóa |

| Mã | Nghĩa | FE nên làm gì |
|---|---|---|
| `200`, `201` | Thành công | Hiện kết quả |
| `202` | Đã nhận, đang xử lý nền | Hiện trạng thái đang xử lý (dùng cho AI) |
| `400` | Dữ liệu gửi lên sai | Hiện lỗi tại từng ô |
| `401` | Chưa đăng nhập hoặc hết phiên | Chuyển tới đăng nhập |
| `403` | Không có quyền | Báo không có quyền |
| `404` | Không tìm thấy | Hiện trang không tồn tại |
| `409` | Dữ liệu vừa bị thay đổi hoặc trùng | Báo và tải lại |
| `500` | Lỗi server | Báo thử lại, gửi `traceId` cho BE |

Mọi response của F-Work có cùng khuôn:

```json
{
  "isSuccess": true,
  "code": 200,
  "message": "Success",
  "value": { "id": 1, "title": "Frontend Intern" },
  "traceId": "...",
  "timestamp": "2027-01-05T08:00:00+00:00"
}
```

Khi lỗi, có thêm `errorCode` (mã cố định, dùng để viết điều kiện) và `errors` (lỗi từng ô). **Không viết điều kiện dựa trên `message`** vì câu chữ có thể đổi.

### 2.3. Công cụ cần quen

- **Chrome DevTools (F12)**: *Console* xem lỗi JavaScript, *Network* xem request gửi gì và nhận gì, *Elements* chỉnh thử CSS.
- **Swagger**: trang liệt kê API của BE, gọi thử được ngay.
- **Terminal**: `cd <thư mục>` để vào thư mục, `ls` để xem file, `Ctrl + C` để dừng chương trình.
- **npm**: `npm install` cài thư viện (chạy sau khi clone, và sau khi pull nếu `package.json` đổi), `npm run dev` chạy web.

### 2.4. File `.env`

Chứa cấu hình riêng của từng máy, không đưa lên Git. Repo có `.env.example` làm mẫu: sao chép thành `.env` rồi điền giá trị.

Ở FE, biến bắt đầu bằng `VITE_` sẽ **nằm trong code gửi tới trình duyệt**, ai cũng xem được. Không đặt mật khẩu hay API key ở đó. LLM chỉ được gọi từ BE.

---

## 3. Tổ chức F-Work-fe

FE dùng **React + Vite, viết bằng JavaScript**. Code chia theo **chức năng**, không chia theo loại file:

```text
src/
├── app/         Khởi động ứng dụng và khai báo đường dẫn
├── features/    Mỗi chức năng một thư mục: jobs, auth, cv...
├── shared/      Thứ nhiều chức năng cùng dùng: Button, layout...
├── lib/         Cấu hình thư viện: gọi API, SignalR
├── assets/      Ảnh, icon
└── styles/      CSS chung: màu, cỡ chữ
```

Bên trong một chức năng:

```text
features/jobs/
├── pages/        Trang hoàn chỉnh, gắn với một đường dẫn
├── components/   Mảnh giao diện của riêng chức năng này
├── hooks/        Logic có state, dùng lại được
└── services.js   Các hàm gọi API
```

**Đặt file ở đâu?**

1. Là cả một trang có đường dẫn riêng → `features/<tên>/pages/`
2. Chỉ một chức năng dùng → `features/<tên>/components/`
3. Từ hai chức năng trở lên dùng → `shared/components/`
4. Hàm gọi API → `features/<tên>/services.js`

Lợi ích: hai người làm hai chức năng hiếm khi sửa cùng một file, nên ít conflict.

Quy tắc viết code chi tiết nằm ở `CODING_CONVENTIONS.md` trong repo `F-Work-fe`.

---

## 4. FE vừa làm vừa học

Không có tuần học riêng. Cách làm mỗi màn hình:

1. **Chép màn hình mẫu** do leader dựng sẵn, đổi tên file và nội dung.
2. **Dựng phần tĩnh** trước, với dữ liệu giả đúng khuôn API contract.
3. **Thêm thao tác**: nhập form, lọc, bấm nút, đang tải, lỗi, trống.
4. **Ghép API thật**: chỉ sửa `services.js`.
5. Gặp chỗ chưa hiểu thì học đúng chỗ đó, rồi làm tiếp.

Làm từ dễ tới khó, mỗi bước chỉ thêm vài thứ mới:

| Thứ tự | Màn hình | Học thêm lúc làm |
|---|---|---|
| 1 | Đăng nhập, đăng ký | JSX, CSS Modules, `useState`, form |
| 2 | Danh sách tin, chi tiết tin | props, `map`, flexbox/grid, React Router |
| 3 | eKYC, doanh nghiệp, tạo tin | Kiểm tra dữ liệu, hiện lỗi từng ô |
| 4 | CV, nộp hồ sơ, theo dõi hồ sơ | `useEffect`, gọi API, tải file lên |
| 5 | Sàng lọc, phỏng vấn, đề nghị, trang Admin | Bảng, modal, nhiều trạng thái |
| 6 | Thông báo, kết quả AI | SignalR (leader làm sẵn phần kết nối) |

Tra cứu khi cần: [React Learn](https://react.dev/learn), [MDN](https://developer.mozilla.org).

**Dùng AI để code:** nên dùng, để đi nhanh hơn. Ba điều bắt buộc:

- Đưa cho AI file `CODING_CONVENTIONS.md`, UC đang làm và màn hình mẫu, để code ra giống nhau.
- Tự chạy thử, và giải thích được code của mình trước khi tạo PR. Giám khảo có thể hỏi bất kỳ ai.
- Không dán API key, `.env` hay dữ liệu người thật vào công cụ AI.

---

## 5. Khi bị kẹt

1. Đọc kỹ dòng lỗi đầu tiên, xem *Console* và *Network*.
2. Tìm nguyên văn câu lỗi trên Google hoặc hỏi AI.
3. Quá **30 phút** không tiến triển thì hỏi nhóm.

Khi hỏi, gửi đủ: đang làm gì, mong đợi gì, thực tế ra sao, ảnh lỗi, đã thử cách nào. Đang trễ việc cũng báo sớm, nhóm sẽ chia lại.
