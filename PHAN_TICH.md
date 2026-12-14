# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | Từng cuộc gọi `<STT>. <MÃ> \| <SĐT>` và `Đang chờ: <n> cuộc gọi` | Hàng trống: `Không có cuộc gọi đang chờ.` |
| 2 | `số điện thoại` (str) | `Đã xếp <MÃ> (<SĐT>), vị trí <n>.` (số đã nghe xong gọi lại được, cấp mã mới) | `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`, `Lỗi: Số <SĐT> đang trong hàng chờ` |
| 3 | Không cần nhập | `Đang nghe <MÃ> (<SĐT>).` | Hàng trống: `Lỗi: Không có cuộc gọi đang chờ` |
| 4 | Không cần nhập | `Tiếp theo: <MÃ> (<SĐT>)` (không lấy ra khỏi hàng) | Hàng trống: `Không có cuộc gọi đang chờ.` |
| Menu | Lựa chọn `1`..`5` (str) | Chạy mục tương ứng; chọn `5` in `Tổng đài kết thúc ca trực. Tạm biệt!` và thoát | Nhập sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo `queue = make_queue()` (3 cuộc gọi `CG001`–`CG003`).
2. Lặp vô hạn:
   - In menu chính, đọc `choice`.
   - Chọn `"1"`: gọi `waiting(queue)` để in danh sách và `queue.size()`.
   - Chọn `"2"`: nhập SĐT, gọi `incoming`; bắt `ValueError` in `Lỗi: ...`.
   - Chọn `"3"`: gọi `answer(queue)`; hàng trống bắt `ValueError` in `Lỗi: ...`.
   - Chọn `"4"`: gọi `queue.peek()`; hàng trống bắt `IndexError` báo không có cuộc gọi.
   - Chọn `"5"`: in lời chào và `break`.
   - Khác `"1"`..`"5"`: báo lựa chọn không hợp lệ và lặp lại.

## 3. Sơ đồ head, tail

- Ban đầu (3 cuộc gọi):
  `head -> [CG001] -> [CG002] -> [CG003] (tail) -> None`
- Nhận 2 cuộc gọi (`CG001`, `CG002`):
  `head -> [CG003] (tail) -> None`
- Nhận tiếp cuộc gọi cuối (`CG003`):
  `head = None`, `tail = None` (cả hai đều về `None`, `_size = 0`)
- Có cuộc gọi mới (`CG004`):
  `head -> [CG004] (tail) -> None` (`head` và `tail` cùng trỏ node mới).

## 4. Big-O và so với list

- Cần cả `head` và `tail` để vừa lấy phần tử ở đầu (`dequeue`, `peek`) vừa thêm phần tử vào cuối (`enqueue`) mà không phải duyệt danh sách.
- Big-O của các phương thức `LinkedQueue`: `enqueue`, `dequeue`, `peek`, `is_empty`, `size` đều là **O(1)** (cập nhật trực tiếp qua `head`, `tail`, `_size`).
- `list.pop(0)` không phù hợp khi hàng chờ dài vì mỗi lần lấy phần tử đầu phải dồn toàn bộ `n - 1` phần tử còn lại sang trái một ô, tốn **O(n)** (nhận `n` cuộc gọi mất `O(n²)`).
