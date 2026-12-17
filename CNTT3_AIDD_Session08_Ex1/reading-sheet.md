# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Bàng Trọng Tú
Lớp: CNTT3

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh                                                   | Mã HTTP | Các việc trả về hoặc mã lỗi                                                                              |
|--------------------------------------------------------|---------|----------------------------------------------------------------------------------------------------------|
| `node scripts/try-request.js GET /tasks`               | 200     | trả về một danh sách các task cới các trường id, title, assignee_id, due_date, done                      |
| `node scripts/try-request.js GET "/tasks?done=false"`  | 200     | trả về một danh sách các task cới các trường id, title, assignee_id, due_date, done=false                |
| `node scripts/try-request.js GET "/tasks?done=maybe"`  | 400     | mã lỗi INVALID_QUERY với message: Tham số done chỉ nhận true hoặc false.                                 |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200     | trả về danh sách các task có title chứa "dang nhap" và các trường id, title, assignee_id, due_date, done |
| `node scripts/try-request.js GET "/tasks?assignee=3"`  | 200     | trả về danh sách các task với assignee_id = 3 và các trường id, title, assignee_id, due_date, done       |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server hiện tại bỏ qua các tham số truy vấn mà nó không biết, không lọc dữ liệu hay báo lỗi mà vẫn trả về HTTP 200 cùng toàn bộ danh sách các việc.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": ...
- B2. Việc chưa có hạn (`due_date` là `null`): ...
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): ...

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Tiêu chí kiểm tra khi truyền từ khóa tìm kiếm thì kết quả khớp một phần chuỗi (substring) trong trường `title`. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Tiêu chí kiểm tra ô tìm khớp không phân biệt dấu tiếng Việt (kể cả `đ`/`d`), không phân biệt chữ hoa/thường và bỏ qua khoảng trắng thừa ở đầu, cuối hoặc giữa các từ. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Ghi một dòng Ngoài phạm vi nêu rõ lần này chưa hỗ trợ tìm theo tên người phụ trách trong ô tìm, đồng thời giới hạn ô tìm chỉ xét trường `title`. |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Tiêu chí kiểm tra các bộ lọc theo người phụ trách, trạng thái `done` và khoảng `due_date` (từ ngày đến ngày) hoạt động đúng riêng lẻ lẫn khi bật kết hợp (phải thỏa mãn tất cả điều kiện). |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Tiêu chí kiểm tra khi lọc theo khoảng hạn ngày thì các việc chưa đặt hạn (`due_date` là `null`) bị loại khỏi kết quả. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Tiêu chí kiểm tra khi tham số tìm kiếm có giá trị rỗng (hoặc chỉ toàn khoảng trắng) thì không lọc theo từ khóa và trả về danh sách như chưa nhập ô tìm. |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Tiêu chí kiểm tra khi không có việc nào thỏa điều kiện tìm kiếm hoặc lọc thì server trả về HTTP 200 cùng mảng JSON rỗng `[]`. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Tiêu chí kiểm tra khi request gửi kèm tham số query không được hỗ trợ thì server trả về lỗi HTTP 400 với mã `INVALID_QUERY`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Tiêu chí kiểm tra dữ liệu trả về vẫn là mảng JSON gồm các việc đủ 5 trường (`id`, `title`, `assignee_id`, `due_date`, `done`) theo đúng thứ tự hiện nay. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Ghi một dòng Ngoài phạm vi nêu rõ lần này chưa hỗ trợ sắp xếp hay chia trang cho `GET /tasks`. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua, không đưa vào spec vì đây là tin nhắn sinh hoạt nội bộ, không liên quan đến yêu cầu API `GET /tasks`. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên chính xác của các tham số query mới cho ô tìm, người phụ trách và khoảng hạn ngày sẽ đặt là gì (ví dụ: `q`, `assignee` hay `assignee_id`, `due_from`/`due_to` hay `from`/`to`)?
- Bộ lọc hạn "từ ngày ... đến ngày ..." có tính gộp cả hai ngày biên không, có cho phép chỉ truyền một đầu (chỉ từ ngày hoặc chỉ đến ngày) không, và nếu ngày bắt đầu lớn hơn ngày kết thúc thì server báo lỗi `400` hay trả mảng rỗng?
- Khi ngày truyền vào bộ lọc sai định dạng `YYYY-MM-DD` hoặc là ngày không có thật (ví dụ `2026-02-30`), server trả về mã lỗi `INVALID_DATE` hay `INVALID_QUERY`?
- Khi lọc theo người phụ trách mà giá trị truyền lên không phải số nguyên dương hoặc là ID không tồn tại trong danh sách thành viên, server trả lỗi `400` (với mã lỗi `INVALID_ASSIGNEE` hay `INVALID_QUERY`) hay trả mảng rỗng `[]`?
- Khi các tham số lọc (`done`, `assignee`, ngày hạn) được gửi với giá trị rỗng (ví dụ `?done=` hoặc `?assignee=`) thì server xem như không bật bộ lọc đó (giống ô tìm rỗng) hay trả lỗi `400 INVALID_QUERY`?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): Request Review

## Tự kiểm trước khi nộp

- [x] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [x] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [x] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [x] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
