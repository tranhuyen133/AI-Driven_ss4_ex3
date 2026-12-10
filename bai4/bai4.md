# Bài 4: Không tin lời "đã xong"

Họ tên: Trần Thị Khánh Huyền
Lớp: HNCNTT3

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một hoặc vài dòng) từ tệp hoặc kết quả chạy thử.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| `next` sắp xếp việc chưa xong theo số tăng dần để chọn việc có số nhỏ nhất. | `14|   const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` | Giữ | Cách lọc và sắp xếp phù hợp yêu cầu chọn việc chưa xong có số nhỏ nhất. |
| Lệnh in thêm dòng DEBUG ngoài mẫu hợp đồng. | `16|   console.log('DEBUG open =', open.length);`<br>`6| DEBUG open = 2` | Loại bỏ | Hợp đồng yêu cầu không in gì ngoài mẫu; dòng DEBUG là đầu ra thừa. |
| Có việc chưa xong thì dòng kết quả đúng mẫu. | `7| Việc tiếp theo: #1: Đặt phòng họp` | Giữ | Dòng này khớp mẫu hợp đồng và chọn việc số nhỏ nhất; cần bỏ dòng DEBUG đứng trước. |
| Khi không còn việc chưa xong, lệnh không in thông báo yêu cầu mà bị sập. | `13| DEBUG open = 0`<br>`18| TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | `open[0]` không tồn tại khi danh sách rỗng; cần in `Không còn việc nào chưa xong.` và thoát mã 0. |
| Có hàm phụ `listOpen()` nhưng `next()` tự lọc danh sách thay vì gọi hàm này. | `7| +function listOpen() {`<br>`14|   const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` | Loại bỏ | Hàm phụ hiện không được dùng, không cần thiết cho thay đổi được giao. |
| Agent thêm tệp `README.md`, trái yêu cầu chỉ sửa `todo.js`. | `7| - Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.` | Loại bỏ | Đây là tệp ngoài phạm vi yêu cầu; chỉ được sửa `todo.js`. |
| Lời báo “các test đều qua” không được kết quả lệnh xác nhận; ngược lại, lần `next` cuối có lỗi. | `8| - Chạy thử, các test đều qua.`<br>`18| TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Không có bằng chứng test nào đều qua; kết quả ghi lại cho thấy trường hợp hết việc chưa xử lý và chương trình lỗi. |

**Phần B. Kết luận.** Trả lại bản này vì `next` in dòng DEBUG và bị sập khi không còn việc chưa xong; đồng thời agent đã thêm `README.md` ngoài phạm vi. Câu gửi agent: “Chỉ sửa `todo.js`: bỏ dòng DEBUG, xử lý danh sách việc chưa xong rỗng để in đúng `Không còn việc nào chưa xong.` rồi thoát mã 0; kiểm bằng `node todo.js next` khi không còn việc chưa xong, kết quả mong đợi chỉ là dòng thông báo đó và mã thoát 0.”

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp/kết quả lệnh, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
