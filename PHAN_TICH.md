# Phân tích và thiết kế: lịch sử xem Galaxy Play

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử (menu phụ 1: mới nhất trước) | Lựa chọn menu chính `1` (`str`), menu phụ `1` (`str`) | Dòng `to_text_backward()` (ví dụ `A -> B -> None`) và dòng `<n> mục` | Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 1. Xem lịch sử (menu phụ 2: cũ nhất trước) | Lựa chọn menu chính `1` (`str`), menu phụ `2` (`str`) | Dòng `to_text()` (ví dụ `A -> B -> None`) và dòng `<n> mục` | Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 2. Xem một phim (`watch`) | Lựa chọn `2` (`str`), tên phim (`str`) | `Đã ghi <tên> vào lịch sử.` (nếu vượt 6 mục thì thêm `Đã bỏ mục cũ nhất: <mục_cũ>.`) | Tên rỗng/sau `strip()` rỗng hoặc `> 40` ký tự: `Lỗi: Tên phim phải có từ 1 đến 40 ký tự` |
| 3. Xóa mục vừa xem (`undo_last`) | Lựa chọn `3` (`str`) | `Đã xóa <tên> khỏi lịch sử.` | Lịch sử trống: `Lỗi: Lịch sử xem đang trống` (`IndexError` nội bộ: `danh sách rỗng, không có phần tử để xóa`) |
| 4. Nhập mục cũ từ thiết bị khác (`import_old`) | Lựa chọn `4` (`str`), tên phim cũ (`str`) | `Đã nhập <tên> vào đầu lịch sử.` | Tên sai trước: `Lỗi: Tên phim phải có từ 1 đến 40 ký tự`; đã đủ 6 mục: `Lỗi: Lịch sử đã đủ 6 mục, không nhập thêm mục cũ` |
| 5. Thoát / Menu chính | Lựa chọn `1-5` (`str`) | Chọn `5`: `Hẹn gặp lại trên Galaxy Play!` và thoát vòng lặp | Chọn sai menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `history = make_history()` (4 mục mẫu, `head` là cũ nhất, `tail` là mới nhất).
2. Vào vòng lặp `while True`:
   - Gọi `show_menu()` và đọc `choice` từ `input("Chọn chức năng (1-5): ").strip()`.
   - Nếu `choice == "1"`: in menu phụ, đọc `sub_choice`; nếu `"1"` in `to_text_backward()` + `<size> mục`; nếu `"2"` in `to_text()` + `<size> mục`; khác thì in `Lựa chọn không hợp lệ.`.
   - Nếu `choice == "2"`: đọc tên phim, gọi `watch(history, raw_title)` (strip & kiểm tra độ dài 1..40, thêm cuối bằng `add_last`, nếu `size > 6` thì gọi `remove_first()` bỏ mục cũ nhất); in kết quả hoặc bắt `ValueError` để in `Lỗi: <thông báo>`.
   - Nếu `choice == "3"`: gọi `undo_last(history)` (gọi `remove_last()`, nếu rỗng chuyển sang `ValueError("Lịch sử xem đang trống")`); in kết quả hoặc bắt `ValueError` để in `Lỗi: <thông báo>`.
   - Nếu `choice == "4"`: đọc tên phim cũ, gọi `import_old(history, raw_title)` (kiểm tra tên trước, nếu `size >= 6` báo `ValueError("Lịch sử đã đủ 6 mục, không nhập thêm mục cũ")`, ngược lại gọi `add_first`); in kết quả hoặc bắt `ValueError` để in `Lỗi: <thông báo>`.
   - Nếu `choice == "5"`: in `Hẹn gặp lại trên Galaxy Play!` và `break`.
   - Các trường hợp khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Sơ đồ prev, next

Quy ước: `head` là mục cũ nhất, `tail` là mục mới nhất; `head.prev = None` và `tail.next = None` khi danh sách không rỗng.

### Trường hợp 3 node: `[A] <-> [B] <-> [C]` (`head = A`, `tail = C`, `size = 3`)

* **Trước `remove_first()`:**
  `head -> [A] <-> [B] <-> [C] <- tail` (`A.prev = None`, `A.next = B`, `B.prev = A`, `B.next = C`, `C.prev = B`, `C.next = None`, `size = 3`).
* **Sau `remove_first()` (trả về `"A"`):**
  `head -> [B] <-> [C] <- tail` (`B.prev = None`, `B.next = C`, `C.prev = B`, `C.next = None`, `size = 2`).
* **Trước `remove_last()`:**
  `head -> [A] <-> [B] <-> [C] <- tail` (`size = 3`).
* **Sau `remove_last()` (trả về `"C"`):**
  `head -> [A] <-> [B] <- tail` (`A.prev = None`, `A.next = B`, `B.prev = A`, `B.next = None`, `size = 2`).

### Trường hợp 1 node: `[A]` (`head = A`, `tail = A`, `size = 1`)

* **Trước `remove_first()` hoặc `remove_last()`:**
  `head -> [A] <- tail` (`A.prev = None`, `A.next = None`, `size = 1`).
* **Sau `remove_first()` hoặc `remove_last()` (trả về `"A"`):**
  `head = None`, `tail = None`, `size = 0` (danh sách rỗng).

## 4. Danh sách đơn và danh sách đôi

| Thao tác | Danh sách đơn (Big-O) | Danh sách đôi (Big-O) | Ghi chú |
|---|---|---|---|
| Thêm đầu (`add_first`) | $O(1)$ | $O(1)$ | Danh sách đôi cần cập nhật thêm `prev` của `head` cũ |
| Thêm cuối (`add_last`) | $O(1)$ nếu có `tail` (hoặc $O(n)$ nếu không có `tail`) | $O(1)$ | Danh sách đôi nối `tail.next` và `new_node.prev` |
| Xóa đầu (`remove_first`) | $O(1)$ | $O(1)$ | Danh sách đôi cần gán `head.prev = None` (nếu còn node) |
| Xóa cuối (`remove_last`) | $O(n)$ (phải duyệt tìm node áp chót) | $O(1)$ | Danh sách đôi lùi trực tiếp bằng `tail.prev` |
| In mới nhất trước | $O(n)$ (cần đảo danh sách hoặc đệ quy/stack) | $O(n)$ | Danh sách đôi duyệt ngược trực tiếp từ `tail` qua `prev` |

* **Bộ nhớ thêm mỗi node:** Danh sách liên kết đôi tốn thêm 1 con trỏ `prev` cho mỗi node so với danh sách liên kết đơn (cùng lưu `value` và con trỏ `next`).