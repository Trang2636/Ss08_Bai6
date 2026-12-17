# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff và tự commit (AGENTS.md: agent không tự commit), chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in người đang trong nhóm chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Thêm `src/dues.js` có hàm `unpaidLines(entries, members, month)` trả các dòng cần in. `src/app.js` chỉ đọc đối số, gọi hàm, in và đặt mã thoát. Dữ liệu chỉ đọc.

**Tech Stack:** Node 22, CommonJS, `node --test` (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES`, `entriesOfMonth`, `loadEntries`, `loadMembers` có sẵn, không viết hàm mới cho tháng, tiền, tên.
- Tính toán nằm trong `src/dues.js`; `src/app.js` chỉ nối lệnh. Lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/`, kể cả khi chạy thử; không sửa test có sẵn (test mới để ở tệp mới); không cài thêm gói npm.
- `npm test` phải qua hết sau mỗi task. Không commit: xong task thì dừng.

---

### Task 1: Tạo `src/dues.js` tính người còn thiếu và trường hợp mọi người đủ

**Files:**
- Create: `src/dues.js`
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`); `monthLabel` (`src/month.js`); `vnd` (`src/format.js`); `samePerson` (`src/people.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]`, `month` là giá trị `parseMonth` trả về.

- [ ] **Step 1: Viết `unpaidLines`**

Lấy khoản của tháng bằng `entriesOfMonth`, chỉ giữ khoản `amount > 0`. Với từng thành viên `active: true` theo thứ tự trong `members`, cộng các khoản có tên `samePerson` với tên thành viên. Ai nộp dưới `MONTHLY_DUES` thì có dòng `- <tên trong members>: còn thiếu <vnd(MONTHLY_DUES - đã nộp)>`. Có người thiếu: dòng đầu `Tháng <monthLabel>: <số người> người chưa nộp đủ (mức <vnd(MONTHLY_DUES)>)`. Không ai thiếu: một dòng `Tháng <monthLabel>: mọi người đã nộp đủ.`

- [ ] **Step 2: Viết test mới `test/dues.test.js` trên dữ liệu thật**

Gọi `unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-11'))` so bằng `assert.deepStrictEqual` với `['Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)', '- Nam: còn thiếu 100.000 đ', '- Hà: còn thiếu 50.000 đ']`; với `'2026-10'` so với `['Tháng 10/2026: mọi người đã nộp đủ.']`.

- [ ] **Step 3: Kiểm**

Run: `npm test`
Expected: dòng tổng kết có `fail 0` (mọi test qua), mã thoát 0.

Run: `git status --short data/`
Expected: không in gì, mã thoát 0.

### Task 2: Nối lệnh `unpaid` vào `src/app.js`, báo lỗi tháng như lệnh `total`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines(entries, members, month)` trong `src/dues.js` (Task 1); `parseMonth`, `loadEntries`, `loadMembers` có sẵn.
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>`.

- [ ] **Step 1: Sửa `src/app.js`**

Lệnh là `unpaid`: thiếu tháng thì `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')`, trả 1; `parseMonth` trả `null` thì in câu `Tháng không hợp lệ: ...` giống hệt lệnh `total`, trả 1; còn lại gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log`, trả 0. Nhánh `total` giữ nguyên.

- [ ] **Step 2: Kiểm người còn thiếu**

Run: `node src/app.js unpaid 2026-11`
Expected:
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
mã thoát 0.

- [ ] **Step 3: Kiểm mọi người đã nộp đủ**

Run: `node src/app.js unpaid 2026-10`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.` mã thoát 0.

- [ ] **Step 4: Kiểm lỗi tháng**

Run: `node src/app.js unpaid 2026-13`
Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` mã thoát 1.

Run: `node src/app.js unpaid 11/2026`
Expected: `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)` mã thoát 1.

Run: `node src/app.js unpaid`
Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>` mã thoát 1.

- [ ] **Step 5: Kiểm phần cũ**

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` mã thoát 0.

Run: `npm test`
Expected: dòng tổng kết có `fail 0` (mọi test qua), mã thoát 0.

### Task 3: Tháng chưa có khoản nộp nào trong sổ

**Files:**
- Modify: `src/dues.js`
- Modify: `test/dues.test.js`

**Interfaces:**
- Produces: `unpaidLines` trả `['Tháng <monthLabel> chưa có khoản nộp nào trong sổ quỹ.']` khi tháng không có khoản `amount > 0` nào (khoản chi không tính là khoản nộp).

- [ ] **Step 1: Sửa `unpaidLines`**

Trước khi xét từng thành viên: tháng không có khoản nộp nào thì trả ngay một dòng báo trên.

- [ ] **Step 2: Thêm test vào `test/dues.test.js`**

Với `parseMonth('2026-12')` so với `['Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.']`.

- [ ] **Step 3: Kiểm**

Run: `node src/app.js unpaid 2026-12`
Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` mã thoát 0.

Run: `npm test`
Expected: dòng tổng kết có `fail 0` (mọi test qua), mã thoát 0.

### Task 4: Chạy lại toàn bộ tiêu chí của spec

**Files:**
- Không tạo, không sửa tệp nào.

**Interfaces:**
- Consumes: lệnh `unpaid` (Task 2, 3), lệnh `total` có sẵn.

- [ ] **Step 1: Chạy từng lệnh của spec**

Run: `node src/app.js unpaid 2026-11`
Expected:
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
mã thoát 0.

Run: `node src/app.js unpaid 2026-10`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.` mã thoát 0.

Run: `node src/app.js unpaid 2026-12`
Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` mã thoát 0.

Run: `node src/app.js unpaid 2026-13`
Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` mã thoát 1.

Run: `node src/app.js unpaid 11/2026`
Expected: `Tháng không hợp lệ: 11/2026 (cần dạng YYYY-MM, ví dụ 2026-11)` mã thoát 1.

Run: `node src/app.js unpaid`
Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>` mã thoát 1.

- [ ] **Step 2: Kiểm phần cũ và dữ liệu**

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` mã thoát 0.

Run: `npm test`
Expected: dòng tổng kết có `fail 0` (mọi test qua), mã thoát 0.

Run: `git status --short data/`
Expected: không in gì, mã thoát 0.

- [ ] **Step 3: Dừng, báo Nam đọc diff**

Không commit; Nam đọc diff rồi tự commit.
