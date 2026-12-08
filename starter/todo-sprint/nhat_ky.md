# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `788cf23` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` trong `src/filters.js`; 3 test phần A và 4 test cũ qua; thử `' Done '` ra `['T3']`, dữ liệu `done: 'false'` và `done: 1` vào nhóm chưa xong, không truyền `status` trả mảng mới đủ 6 việc |
| 2 | B | `4133b19` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm `formatLocalDate` và thân hàm `countOverdueByAssignee` trong `src/report.js`; 2 test phần B qua; thử `new Date(2026, 11, 8, 0, 30)` ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, `now` không hợp lệ ném lỗi `Thời điểm không hợp lệ`, dữ liệu `done: 'false'` và `assignee` toàn khoảng trắng xử lý đúng |
| 3 | C | `c4f6c46` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ sửa thân hàm `renameTask` trong `src/tasks.js`; 3 test phần C qua; thử `'   '`, `null`, `123` đều ném `Tiêu đề phải là chuỗi khác rỗng`, chuỗi 61 ký tự ném `Tiêu đề tối đa 60 ký tự`, chuỗi 60 ký tự kèm khoảng trắng hai đầu hợp lệ và giữ nguyên danh sách gốc |
| - | D | `53f3553` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết thân hàm `renderTabs` trong `src/tabs.js`; toàn bộ 14/14 test qua; thử `'ACTIVE'` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)` và `' Done '` chọn Đã xong |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa `src/filters.js`, viết hàm `filterByStatus(tasks, status)` giữ nguyên các hàm và tệp khác. Một việc được coi là đã xong khi và chỉ khi `done === true` (các giá trị như `false`, `'false'`, `1`, hoặc thiếu trường `done` đều là chưa xong). `status` bỏ khoảng trắng hai đầu và không phân biệt hoa thường: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong, `'done'` lấy việc đã xong; mọi giá trị khác (kể cả `undefined`, `null`, số) đều trả về mọi việc và không báo lỗi. Luôn trả về mảng mới giữ nguyên thứ tự và không làm thay đổi danh sách gốc.

### Lượt 2

Chỉ sửa `src/report.js`, viết hàm `countOverdueByAssignee(tasks, now)`. Việc quá hạn là việc có `done !== true` và trường `due` (`YYYY-MM-DD`) nhỏ hơn ngày của `now` theo giờ địa phương của máy (tránh dùng UTC như `toISOString`), không tính hạn trống (`null`, `''`, thiếu trường `due`) hoặc hạn đúng ngày của `now`. Tên người phụ trách bỏ khoảng trắng hai đầu; nếu rỗng, `null` hoặc thiếu trường `assignee` thì gộp vào `'Chưa giao'`. Chỉ trả về các khóa có ít nhất 1 việc quá hạn (không ai thì trả `{}`). Nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`. Không làm thay đổi mảng hay đối tượng đầu vào.

### Lượt 3

Chỉ sửa `src/tasks.js`, viết hàm `renameTask(list, id, newTitle)`, giữ nguyên `tasks` và `markDone`. Kiểm tra `newTitle`: nếu không phải chuỗi hoặc rỗng sau khi `trim()` thì ném `Error('Tiêu đề phải là chuỗi khác rỗng')`; nếu dài hơn 60 ký tự sau khi `trim()` thì ném `Error('Tiêu đề tối đa 60 ký tự')`. Nếu không tìm thấy việc có mã `id` trong `list` thì ném `Error('Không có việc ' + id)`. Trả về mảng mới với tiêu đề đã `trim()` cho việc có mã `id`, giữ nguyên các trường và phần tử khác, không sửa danh sách gốc.
