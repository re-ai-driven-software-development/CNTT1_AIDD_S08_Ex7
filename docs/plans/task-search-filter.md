# Tìm kiếm và lọc danh sách việc Implementation Plan

**Spec:** `docs/specs/task-search-filter.md`

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận thêm tham số `q`, `assignee_id`, `due_from`, `due_to` (cùng `done` đã có) để app di động tìm kiếm và lọc danh sách việc.

**Architecture:** Thêm `src/utils/text.js` (`foldText` để chuẩn hóa chữ tiếng Việt) và `src/utils/task-filter.js` (`parseTaskFilter` đọc và kiểm tham số, `filterTasks` lọc danh sách). `handleListTasks` trong `src/routes/tasks.js` gọi hai hàm này và trả lỗi bằng `sendError`. Dữ liệu `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

## Global Constraints

- Tham số snake_case: `q`, `done`, `assignee_id`, `due_from`, `due_to`; lỗi tham số luôn trả HTTP 400 mã `INVALID_QUERY` qua `sendError(res, status, code, message)`.
- Tái sử dụng `cleanTitle`, `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`); không viết hàm trùng việc.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...` (kiểm bởi `npm run check`).
- Không sửa `data/`, `scripts/`, `tools/`, `package.json`, test có sẵn; không cài gói npm; không tự commit.

## Review Focus

- Chữ `đ`, `Đ`: `normalize('NFD')` không tách `đ` thành `d`, cần đổi riêng `đ`/`Đ` để `"dat phong"` tìm ra việc #4.
- Ô tìm rỗng hoặc chỉ có khoảng trắng (`q=`, `q=   `): coi như không tìm, trả đủ 6 việc.
- Việc chưa đặt hạn (#4, `due_date: null`) phải bị loại khi có `due_from` hoặc `due_to`.
- Tham số lạ đi kèm tham số đúng (ví dụ `q=x&assignee=3`) vẫn trả HTTP 400 `INVALID_QUERY`.

---

### Task 1: Chuẩn hóa chữ tiếng Việt để tìm

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle(text) -> string | null` trong `src/utils/input.js` (có sẵn).
- Produces: `foldText(text) -> string` (bỏ khoảng trắng thừa, chữ thường, bỏ dấu, đổi `đ`/`Đ` thành `d`; rỗng, chỉ khoảng trắng hoặc không phải chuỗi thì trả `""`).

- [ ] **Step 1: Viết `foldText(text)` trong `src/utils/text.js`**

Gọi `cleanTitle(text)`; nếu `null` trả `""`. Sau đó `toLowerCase()`, đổi `đ` thành `d`, gọi `normalize('NFD')` rồi xóa ký tự dấu `\u0300-\u036f`.

- [ ] **Step 2: Kiểm tra hàm `foldText` và quy ước tên**

Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(JSON.stringify([foldText('  ĐĂNG   Nhập '), foldText('Đặt phòng họp'), foldText('   '), foldText(undefined)]))"`
Expected: `["dang nhap","dat phong hop","",""]`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để đọc diff** (không commit)

### Task 2: Đọc và kiểm tham số tìm, lọc

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`) (có sẵn).
- Produces: `parseTaskFilter(query: URLSearchParams) -> { filter } | { error: string }`, với `filter = { q: string, done: true | false | null, assigneeId: number | null, dueFrom: string | null, dueTo: string | null }`.

- [ ] **Step 1: Viết `parseTaskFilter(query)` trong `src/utils/task-filter.js`**

Kiểm tra theo thứ tự:
1. Tên tham số ngoài tập `q`, `done`, `assignee_id`, `due_from`, `due_to` → trả `error`.
2. `done` qua `parseFlag` (giữ câu lỗi cũ `Tham số done chỉ nhận true hoặc false.`).
3. `assignee_id` qua `parseId` (rỗng hoặc không phải số nguyên dương → trả `error`).
4. `due_from`, `due_to` qua `isValidDate`.
5. Nếu có cả `due_from` và `due_to` mà `due_from > due_to` → trả `error`.

- [ ] **Step 2: Kiểm tra các trường hợp tham số hợp lệ và sai**

Run: `node -e "const { parseTaskFilter } = require('./src/utils/task-filter'); for (const s of ['q=&done=false', 'assignee_id=3&due_from=2026-12-10', 'assignee_id=abc', 'assignee_id=', 'due_from=2026-02-30', 'due_from=2026-12-14&due_to=2026-12-10', 'q=x&assignee=3']) { const r = parseTaskFilter(new URLSearchParams(s)); console.log(s, '->', r.error ? 'lỗi: ' + r.error : JSON.stringify(r.filter)); }"`
Expected:
```
q=&done=false -> {"q":"","done":false,"assigneeId":null,"dueFrom":null,"dueTo":null}
assignee_id=3&due_from=2026-12-10 -> {"q":"","done":null,"assigneeId":3,"dueFrom":"2026-12-10","dueTo":null}
assignee_id=abc -> lỗi: assignee_id phải là số nguyên dương.
assignee_id= -> lỗi: assignee_id phải là số nguyên dương.
due_from=2026-02-30 -> lỗi: due_from phải là ngày có thật, dạng YYYY-MM-DD.
due_from=2026-12-14&due_to=2026-12-10 -> lỗi: due_from phải trước hoặc bằng due_to.
q=x&assignee=3 -> lỗi: Tham số không hỗ trợ: assignee. Dùng q, done, assignee_id, due_from, due_to.
```

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

- [ ] **Step 3: Dừng để đọc diff** (không commit)

### Task 3: Lọc danh sách việc

**Files:**
- Modify: `src/utils/task-filter.js` (thêm hàm `filterTasks` và xuất trong `module.exports`)

**Interfaces:**
- Consumes: `foldText` (Task 1); dạng `filter` từ `parseTaskFilter` (Task 2).
- Produces: `filterTasks(tasks: Task[], filter) -> Task[]` (giữ đúng thứ tự gốc; lọc theo điều kiện AND; lọc hạn tính cả hai đầu và bỏ việc `due_date === null`).

- [ ] **Step 1: Viết `filterTasks(tasks, filter)` trong `src/utils/task-filter.js`**

Chuẩn hóa `needle = foldText(filter.q)`; nếu `needle !== ""` thì giữ việc có `foldText(t.title).includes(needle)`. Áp dụng tiếp `done`, `assigneeId`, `dueFrom`, `dueTo` nếu khác `null`.

- [ ] **Step 2: Kiểm tra trên bản đọc `data/tasks.json`**

Run: `node -e "const tasks = require('./data/tasks.json'); const { parseTaskFilter, filterTasks } = require('./src/utils/task-filter'); for (const s of ['q=dang nhap', 'q=dat phong', 'q=', 'q=   ', 'q=thanh toán', 'assignee_id=3', 'assignee_id=9', 'assignee_id=3&done=false', 'due_from=2026-12-10&due_to=2026-12-14', 'due_to=2026-12-31']) console.log(s, '->', JSON.stringify(filterTasks(tasks, parseTaskFilter(new URLSearchParams(s)).filter).map(t => t.id)))"`
Expected:
```
q=dang nhap -> [1,5]
q=dat phong -> [4]
q= -> [1,2,3,4,5,6]
q=    -> [1,2,3,4,5,6]
q=thanh toán -> []
assignee_id=3 -> [1,5]
assignee_id=9 -> []
assignee_id=3&done=false -> [5]
due_from=2026-12-10&due_to=2026-12-14 -> [2,3,5]
due_to=2026-12-31 -> [1,2,3,5,6]
```

Run: `git status --short data/`
Expected: không in gì

- [ ] **Step 3: Dừng để đọc diff** (không commit)

### Task 4: Nối vào GET /tasks và cập nhật docs/api.md

**Files:**
- Modify: `src/routes/tasks.js` (`handleListTasks`; bỏ `parseFlag` nếu không còn dùng)
- Modify: `docs/api.md` (cập nhật dòng `GET /tasks`)

**Interfaces:**
- Consumes: `parseTaskFilter` (Task 2), `filterTasks` (Task 3).
- Produces: `GET /tasks` hỗ trợ `q`, `done`, `assignee_id`, `due_from`, `due_to` đúng theo spec.

- [ ] **Step 1: Sửa `handleListTasks` trong `src/routes/tasks.js`**

Gọi `parseTaskFilter(query)`; có `error` thì `sendError(res, 400, 'INVALID_QUERY', error)`; không có lỗi thì `sendJson(res, 200, filterTasks(readTasks(), filter))`.

- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong `docs/api.md`**

Ghi đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`, quy tắc tìm (không phân biệt hoa/thường, dấu, `đ`/`Đ`, khoảng trắng thừa; rỗng là không tìm), lọc hạn bỏ việc chưa đặt hạn, các lỗi 400 `INVALID_QUERY`.

- [ ] **Step 3: Kiểm tra đủ các tiêu chí của spec bằng `scripts/try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: `HTTP 200`, mảng việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"`
Expected: `HTTP 200`, mảng việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: `HTTP 200`, mảng việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: `HTTP 200`, mảng việc #4.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "`
Expected: `HTTP 200`, mảng việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: `HTTP 200`, mảng đủ 6 việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?q=   "`
Expected: `HTTP 200`, mảng đủ 6 việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?q=thanh toán"`
Expected: `HTTP 200`, `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: `HTTP 200`, mảng việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"`
Expected: `HTTP 200`, mảng việc #5.

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`
Expected: `HTTP 200`, mảng việc #3.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: `HTTP 200`, mảng việc #2, #3, #5.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"`
Expected: `HTTP 200`, mảng việc #1, #2, #3, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: `HTTP 200`, `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee=3"`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET /tasks`
Expected: `HTTP 200`, mảng đủ 6 việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: `HTTP 400`, mã `INVALID_QUERY`.

- [ ] **Step 4: Kiểm tra tổng thể và trạng thái dữ liệu**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`

Run: `git status --short data/ test/`
Expected: không in gì

- [ ] **Step 5: Dừng để đọc diff** (không commit)
