# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: DinhLuIT
- Lớp: CNTT1
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 28/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Ô tìm kiếm cần tìm theo trường nào của việc (chỉ tên việc, hay cả tên người phụ trách)? | Lựa chọn | Chị Linh: "Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau." | Lời chị Linh |
| 2 | Cách khớp chữ trong ô tìm: phân biệt hoa/thường, dấu tiếng Việt, chữ đ/Đ và khoảng trắng thừa xử lý ra sao? | Câu mở | Hà: "Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ("dang nhap"), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." | Lời Hà |
| 3 | Cần những bộ lọc nào ngoài `done`, và khi bật nhiều bộ lọc cùng lúc thì kết hợp thế nào? | Câu mở | Hà: "Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn "từ ngày ... đến ngày ...". Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật." | Lời Hà |
| 4 | Việc chưa đặt hạn (`due_date: null`) có được đưa vào kết quả khi lọc theo khoảng hạn không? | Lựa chọn | Chị Linh: "Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." | Lời chị Linh |
| 5 | Khi ô tìm rỗng (`q=`) và khi các tham số lọc khác rỗng (`assignee_id=`, `due_from=`, `due_to=`) thì trả gì? | Lựa chọn | Hà: "Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm." Tham số lọc khác mà rỗng thì trả 400 `INVALID_QUERY` giống `done=` hiện tại. | Lời Hà; Mình quyết (theo cách `done=` đang hoạt động) |
| 6 | Khi không tìm thấy việc nào hoặc lọc theo `assignee_id` không có trong nhóm thì trả gì? | Lựa chọn | Hà: "Không tìm thấy gì thì trả mảng rỗng, app tự hiện chữ "Không tìm thấy việc nào"." Với `assignee_id` không có trong nhóm cũng trả `[]` vì đây là lọc chứ không phải giao việc. | Lời Hà; Đồng ý đề xuất |
| 7 | Khi gửi tham số sai tên hoặc giá trị không hợp lệ (`assignee=3`, `due_from=2026-02-30`, `due_from > due_to`) thì xử lý thế nào? | Lựa chọn | Hà: "App rẽ nhánh theo mã lỗi như bây giờ (`done=maybe` đang trả 400 `INVALID_QUERY`). Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình." `due_from` sau `due_to` trả 400 `INVALID_QUERY`. | Lời Hà; Đồng ý đề xuất |
| 8 | Lần này có cần sắp xếp, chia trang hay đổi dạng dữ liệu trả về của `GET /tasks` không? | Lựa chọn | Hà: "Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay (mảng việc, mỗi việc đủ các trường), app đang đọc đúng dạng đó." Chị Linh: "Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay." | Lời Hà; Lời chị Linh |
| 9 | Đề xuất 3 cách làm: Cách 1 thêm tham số `q`, `assignee_id`, `due_from`, `due_to` vào `GET /tasks`; Cách 2 tạo endpoint mới `GET /tasks/search`; Cách 3 lọc ở phía app. | Cách làm | Cách 1. App đang gọi `GET /tasks` và bộ lọc `done` đã nằm ở đây, đỡ trùng lặp. | Mình quyết (tránh trùng lặp với `done`, không bắt app đổi endpoint) |
| 10 | Agent trình bày lại toàn bộ thiết kế (tên tham số snake_case, quy tắc chuẩn hóa text kể cả đ→d, lỗi 400 `INVALID_QUERY`, ngoài phạm vi) và hỏi "Điều gì sai hoặc còn thiếu?". | Trình bày lại | Đã đối chiếu với lời chị Linh, Hà và `AGENTS.md`: đúng và đủ. Chưa viết code, chỉ làm spec và plan. | Đồng ý đề xuất |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Thêm 4 tham số mới `q`, `assignee_id`, `due_from`, `due_to` vào `GET /tasks` cùng `done` đang có, giữ nguyên dạng phản hồi là mảng việc theo thứ tự cũ (mình quyết, lời Hà, lời chị Linh).
- Ô tìm `q` chỉ tìm trong `title`, khớp một phần sau khi bỏ khoảng trắng thừa, chuyển chữ thường, bỏ dấu tiếng Việt và đổi `đ`/`Đ` thành `d`/`D` (lời chị Linh, lời Hà).
- Kết hợp nhiều bộ lọc theo điều kiện AND; lọc theo khoảng hạn tính cả hai đầu `due_from` và `due_to` và loại bỏ việc có `due_date: null` (lời Hà, lời chị Linh).
- `q=` (hoặc chỉ có khoảng trắng) coi như không tìm và trả đủ danh sách; không có kết quả phù hợp trả HTTP 200 kèm `[]` (lời Hà).
- Tham số lạ, `done` sai, `assignee_id` rỗng/không phải số nguyên dương, ngày không hợp lệ, hoặc `due_from > due_to` đều trả HTTP 400 với mã lỗi sẵn có `INVALID_QUERY` (lời Hà, mình quyết, đề xuất của agent mình đồng ý).
- `assignee_id` hợp lệ về định dạng nhưng không tồn tại trong nhóm thì trả HTTP 200 kèm `[]` (đề xuất của agent mình đồng ý).
- Chưa làm sắp xếp, chia trang, tìm theo tên người phụ trách, hoặc giao diện app (lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): 7/7 mục đạt (20 tiêu chí chấp nhận, đủ 7 loại trường hợp biên).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Đã đối chiếu từng tiêu chí với `starter/requester-notes.md` và `data/tasks.json` (việc #1 đến #6); kiểm tra rõ việc #4 (`due_date: null`) bị bỏ khi lọc theo hạn, `q=   ` trả đủ 6 việc, `assignee_id=9` trả `[]`, tham số lạ `assignee=3` trả 400 `INVALID_QUERY`.
- `node check.mjs spec <tệp spec>` sau khi sửa: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: 7/7 mục đạt (4 task nhỏ, đủ 20/20 tiêu chí của spec).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Cả 4 task được tách rõ (`text.js`, `parseTaskFilter`, `filterTasks`, nối vào `handleListTasks` và `docs/api.md`), không task nào ôm cả tính năng; thứ tự phụ thuộc đúng; mỗi task đều có dòng `Run:` và `Expected:` cụ thể, bao phủ hết 20/20 tiêu chí chấp nhận và giữ nguyên `data/`, `test/`.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 10 | 0 | Không |
| Plan | 1 | 0 | Không |
