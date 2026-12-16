# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang hoạt động chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Thêm `src/dues.js` xuất `unpaidLines(entries, members, month)` xử lý lọc, cộng dồn và định dạng dòng in. `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in kết quả và đặt mã thoát. Dữ liệu `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`).
- Dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `entriesOfMonth`, `MONTHLY_DUES` có sẵn; không viết lại hàm trùng chức năng.
- Lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/` (kể cả khi chạy thử); không cài thêm gói npm.
- `npm test` phải qua hết sau mỗi task; xong mỗi task thì dừng để Nam đọc diff.

---

### Task 1: Tạo `src/dues.js` tính danh sách người chưa nộp đủ quỹ

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth(entries, month)` từ `src/ledger.js`; `monthLabel(month)` từ `src/month.js`; `vnd(amount)` từ `src/format.js`; `samePerson(a, b)` từ `src/people.js`.
- Produces: `unpaidLines(entries, members, month) -> string[]` trong `src/dues.js`.

- [ ] **Step 1: Viết hàm `unpaidLines` trong `src/dues.js`**

Lọc các khoản trong tháng bằng `entriesOfMonth(entries, month)`, chỉ giữ khoản nộp quỹ (`amount > 0`, bỏ qua khoản chi âm). Nếu không có khoản nộp nào, trả về `[\`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.\`]`. Ngược lại, lọc thành viên có `active === true` theo đúng thứ tự trong `members`, cộng dồn các khoản nộp khớp tên bằng `samePerson`, tính số còn thiếu so với `MONTHLY_DUES`. Nếu ai cũng nộp đủ, trả về `[\`Tháng ${monthLabel(month)}: mọi người đã nộp đủ.\`]`; nếu còn người thiếu, trả về dòng tiêu đề và danh sách `- <tên>: còn thiếu <số tiền>` định dạng bằng `vnd`.

- [ ] **Step 2: Kiểm tra trực tiếp `unpaidLines` trên dữ liệu thật**

Run: `node -e "const { parseMonth } = require('./src/month'); const { loadEntries, loadMembers } = require('./src/ledger'); const { unpaidLines } = require('./src/dues'); for (const k of ['2026-11','2026-10','2026-12']) console.log(unpaidLines(loadEntries(), loadMembers(), parseMonth(k)).join('\n'));"`
Expected (mã thoát 0):
`Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`
`- Nam: còn thiếu 100.000 đ`
`- Hà: còn thiếu 50.000 đ`
`Tháng 10/2026: mọi người đã nộp đủ.`
`Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

- [ ] **Step 3: Kiểm tra bộ test hiện có**

Run: `npm test`
Expected (mã thoát 0): `# fail 0`

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` cho tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth(text)` từ `src/month.js`; `loadEntries()`, `loadMembers()` từ `src/ledger.js`; `unpaidLines(entries, members, month)` từ `src/dues.js`.
- Produces: nhánh lệnh `unpaid` trong `main(args)` xử lý tháng hợp lệ cho `node src/app.js unpaid <YYYY-MM>`.

- [ ] **Step 1: Thêm nhánh `command === 'unpaid'` gọi `unpaidLines` trong `src/app.js`**

Khi `command === 'unpaid'`, đọc tháng bằng `parseMonth(monthText)`, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng qua `console.log` và trả về `0`.

- [ ] **Step 2: Kiểm tra các tháng hợp lệ trên dòng lệnh**

Run: `node src/app.js unpaid 2026-11`
Expected (mã thoát 0):
`Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`
`- Nam: còn thiếu 100.000 đ`
`- Hà: còn thiếu 50.000 đ`

Run: `node src/app.js unpaid 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: mọi người đã nộp đủ.`

Run: `node src/app.js unpaid 2026-12`
Expected (mã thoát 0): `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`

---

### Task 3: Bổ sung kiểm tra tham số và báo lỗi cho lệnh `unpaid` trong `src/app.js`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth(text)` từ `src/month.js`.
- Produces: kiểm tra thiếu tháng, sai định dạng tháng và thông báo lỗi `console.error` với mã thoát `1` cho lệnh `unpaid`.

- [ ] **Step 1: Thêm nhánh báo lỗi khi thiếu hoặc sai định dạng tháng trong `src/app.js`**

Nếu `monthText === undefined`, in `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả về `1`. Nếu `parseMonth(monthText)` trả về `null`, in `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và trả về `1`. Cập nhật thông báo lệnh không có thành `Các lệnh: total, unpaid`.

- [ ] **Step 2: Kiểm tra các trường hợp báo lỗi và lệnh `total` không đổi**

Run: `node src/app.js unpaid`
Expected (mã thoát 1): `Cách dùng: node src/app.js unpaid <YYYY-MM>`

Run: `node src/app.js unpaid 2026-13`
Expected (mã thoát 1): `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js unpaid 11/2026`
Expected (mã thoát 1): `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)`

Run: `node src/app.js total 2026-10`
Expected (mã thoát 0): `Tháng 10/2026: thu 500.000 đ, chi 80.000 đ (6 khoản)`

---

### Task 4: Thêm test tự động cho `src/dues.js` và kiểm tra tính năng cũ

**Files:**
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` từ `src/dues.js`; `parseMonth(text)` từ `src/month.js`; `loadEntries()`, `loadMembers()` từ `src/ledger.js`.
- Produces: bộ kiểm thử đơn vị cho `unpaidLines` chạy qua `npm test`.

- [ ] **Step 1: Tạo `test/dues.test.js`**

Dùng `node:test` và `node:assert/strict` viết các test case cho `unpaidLines`:
- Tháng `2026-11` trên dữ liệu thật: kiểm tra cộng dồn `"bình "` + `"Bình"`, bỏ qua khoản chi âm của Linh, bỏ qua An (`active: false`), in đúng Nam thiếu `100.000 đ` và Hà thiếu `50.000 đ`.
- Tháng `2026-10` trên dữ liệu thật: in `Tháng 10/2026: mọi người đã nộp đủ.`.
- Tháng `2026-12` chưa có khoản nộp: in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`.
- Tháng chỉ có khoản chi âm (không có khoản nộp dương): vẫn báo chưa có khoản nộp nào trong sổ quỹ.

- [ ] **Step 2: Chạy toàn bộ bộ test và kiểm tra `data/` không đổi**

Run: `npm test`
Expected (mã thoát 0): `# fail 0`

Run: `git status --short data/`
Expected (mã thoát 0): (không có đầu ra)
