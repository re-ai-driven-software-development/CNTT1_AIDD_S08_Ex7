# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 28/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: DinhLuIT · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app di động của nhóm (Hà làm app, chị Linh dùng khi họp sáng thứ Hai), mình muốn gõ một phần tên việc và bật các bộ lọc theo người phụ trách, trạng thái xong, khoảng hạn, để thấy ngay đúng những việc mình cần mà không phải cuộn cả danh sách.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự số việc (hoặc mã lỗi).
1. Tìm theo một phần tên: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5.
2. Không phân biệt hoa thường: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"` → HTTP 200, việc #1, #5.
3. Không phân biệt dấu: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5.
4. Chữ đ gõ thành d: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, việc #4.
5. Khoảng trắng thừa ở đầu, cuối, giữa: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "` → HTTP 200, việc #1, #5.
6. Ô tìm rỗng (app gửi khi người dùng xóa ô tìm): `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6 như `GET /tasks`.
7. Ô tìm chỉ có khoảng trắng: `node scripts/try-request.js GET "/tasks?q=   "` → HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6.
8. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=thanh toán"` → HTTP 200, `[]`.
9. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1, #5.
10. Kết hợp hai bộ lọc: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"` → HTTP 200, việc #5.
11. Kết hợp ô tìm và hai bộ lọc: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"` → HTTP 200, việc #3.
12. Khoảng hạn, tính cả hai đầu, bỏ việc chưa có hạn: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3, #5.
13. Chỉ một đầu khoảng hạn: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"` → HTTP 200, việc #1, #2, #3, #5, #6 (việc #4 chưa có hạn).
14. Thành viên không có trong nhóm: `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]`.
15. Số thành viên sai dạng: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã `INVALID_QUERY`.
16. Ngày không có thật: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã `INVALID_QUERY`.
17. Khoảng hạn ngược: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"` → HTTP 400, mã `INVALID_QUERY`.
18. Tham số lọc rỗng (khác ô tìm): `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã `INVALID_QUERY`.
19. Tham số lạ (gõ nhầm tên): `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, mã `INVALID_QUERY`.
20. Không ảnh hưởng phần cũ: `node scripts/try-request.js GET /tasks` → HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6; `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã `INVALID_QUERY`; `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Sắp xếp và chia trang danh sách (chị Linh: lần này chưa cần; thứ tự giữ theo số việc).
- Tìm theo tên người phụ trách hay trong trường khác ngoài tên việc (chị Linh: để lần sau).
- Tìm gần đúng khi gõ sai chính tả, xếp kết quả theo mức khớp.
- Endpoint mới hay đổi dạng phản hồi: vẫn là mảng việc như `GET /tasks` (Hà: app đang đọc đúng dạng đó).
- Giao diện ô tìm, nút lọc trên app (việc của Hà).

## Cách tìm và lọc đã chốt
- Ô tìm khớp khi tên việc chứa chuỗi gõ vào, sau khi cả hai bên bỏ khoảng trắng thừa, đổi về chữ thường, bỏ dấu và đổi đ thành d (lời Hà).
- Nhiều bộ lọc cùng bật thì việc phải thỏa hết (lời Hà). Lọc theo hạn bỏ việc chưa đặt hạn (lời chị Linh).
- Ô tìm rỗng hoặc chỉ có khoảng trắng là không tìm (lời Hà); tham số lọc khác mà rỗng là lỗi, như `done=` hiện nay (mình quyết, theo cách `done` đang chạy).
- Tham số không hỗ trợ trả 400 `INVALID_QUERY` (lời Hà: gõ nhầm tên phải báo lỗi).
- `assignee_id` không có trong nhóm trả `[]`, không báo lỗi (đề xuất của agent mình đồng ý: đây là lọc, không phải giao việc; app chỉ gửi số có trong danh sách thành viên).
- `due_from` sau `due_to` là lỗi 400 `INVALID_QUERY` (đề xuất của agent mình đồng ý).

## Ràng buộc (từ AGENTS.md)
- Tên tham số viết snake_case (`q`, `done`, `assignee_id`, `due_from`, `due_to`).
- Lỗi trả bằng `sendError(res, status, code, message)` với mã có sẵn `INVALID_QUERY`, không thêm mã mới.
- Tái sử dụng hàm có sẵn trong `src/utils/` (`parseId`, `parseFlag`, `isValidDate`, `cleanTitle`).
- Cập nhật dòng `GET /tasks` trong `docs/api.md`.
- Không sửa `data/`, `scripts/`, `tools/`, `package.json`, test có sẵn; không cài gói npm; `npm run check` sạch trước khi báo xong.

## Các cách đã cân nhắc
- Chọn: thêm tham số vào `GET /tasks`. App đang gọi đúng đường này, bộ lọc `done` cũng đã ở đây.
- Bỏ: endpoint mới `GET /tasks/search`. Hai chỗ cùng lọc `done`, app phải đổi đường gọi.
- Bỏ: app tải cả danh sách rồi tự lọc. Không bỏ dấu, không báo lỗi tham số giống nhau ở mọi nơi; danh sách dài dần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/utils/`; câu báo lỗi cụ thể đi kèm mã `INVALID_QUERY`.
