# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | _items sau thao tác | Trả về |
|---|---|---|
| shelf = BoxStack() | [] | (khởi tạo) |
| shelf.push("TH01") | ['TH01'] | None |
| shelf.push("TH02") | ['TH01', 'TH02'] | None |
| shelf.push("TH03") | ['TH01', 'TH02', 'TH03'] | None |
| shelf.peek() | ['TH01', 'TH02', 'TH03'] | 'TH01' |
| shelf.pop() | ['TH02', 'TH03'] | 'TH01' |
| shelf.peek() | ['TH02', 'TH03'] | 'TH02' |
| shelf.pop() | ['TH03'] | 'TH02' |
| shelf.pop() | [] | 'TH03' |
| shelf.is_empty() | [] | True |
| shelf.peek() | [] | Ném ngoại lệ IndexError: list index out of range |

- Thùng được coi là "trên cùng": Mã hiện tại luôn truy cập chỉ số `0` (`self._items[0]` và `self._items.pop(0)`), nên thùng đặt vào đầu tiên (nằm ở đáy chồng) bị coi nhầm là thùng trên cùng.

## 2. Đỉnh ở đầu hay cuối list; push và pop

- Vị trí đỉnh hiện tại: `push()` dùng `append()` nên đặt phần tử mới vào cuối list, trong khi `pop()` và `peek()` lại thao tác ở đầu list (chỉ số `0`).
- Tính đồng nhất đầu thao tác: `push` và `pop` đang làm việc ở hai đầu ngược nhau (biến cấu trúc thành hàng đợi FIFO thay vì ngăn xếp LIFO).
- Điều kiện LIFO: Để đảm bảo nguyên tắc vào sau, ra trước (LIFO), `push`, `pop` và `peek` bắt buộc phải thao tác trên cùng một đầu (cụ thể với Python `list` là ở cuối danh sách).

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa
- Số tham chiếu dịch chuyển: Với chồng n thùng, `self._items.pop(0)` xóa phần tử đầu tiên và buộc Python phải dịch chuyển toàn bộ n - 1 phần tử còn lại sang trái 1 vị trí. Khi lấy hết cả n thùng, tổng số lần dịch tham chiếu là: `(n - 1) + (n - 2) + ... + 1 + 0 = n(n - 1) / 2`.
- Độ phức tạp Big-O:
  - Trước khi sửa: 1 lần `pop(0)` tốn O(n); lấy hết n thùng tốn O(n^2).
  - Sau khi sửa (dùng `pop()` ở cuối list): 1 lần `pop()` tốn O(1); lấy hết n thùng tốn O(n).

## 4. peek trên chồng rỗng

- Nguyên nhân lỗi: Phương thức `peek()` gọi trực tiếp `return self._items[0]` mà không kiểm tra `self.is_empty()`. Khi `_items` rỗng (`[]`), chỉ số `0` không tồn tại nên Python tự ném lỗi mặc định `IndexError: list index out of range`.
- Cách sửa theo đặc tả: Kiểm tra `if self.is_empty(): raise IndexError("ngăn xếp rỗng")` trước khi trả về phần tử cuối `self._items[-1]`.

## 5. Các thứ tự lấy ra có thể với 3 thùng

Giả sử xếp lần lượt TH01 -> TH02 -> TH03 và có thể lấy ra xen kẽ bất cứ lúc nào, có 5 thứ tự lấy ra hợp lệ (tương ứng số Catalan C_3 = 5):

1. `TH01, TH02, TH03` (push TH01 -> pop -> push TH02 -> pop -> push TH03 -> pop)
2. `TH01, TH03, TH02` (push TH01 -> pop -> push TH02 -> push TH03 -> pop -> pop)
3. `TH02, TH01, TH03` (push TH01 -> push TH02 -> pop -> pop -> push TH03 -> pop)
4. `TH02, TH03, TH01` (push TH01 -> push TH02 -> pop -> push TH03 -> pop -> pop)
5. `TH03, TH02, TH01` (push TH01 -> push TH02 -> push TH03 -> pop -> pop -> pop)

(Thứ tự duy nhất không thể xảy ra là `TH03, TH01, TH02` vì khi TH03 đã vào ngăn xếp thì TH02 đang nằm đè lên trên TH01).

- Kết luận: Thứ tự `TH01, TH02, TH03` có thể xảy ra nếu nhân viên cứ đặt lên 1 thùng là lấy ra ngay thùng đó trước khi đặt thùng tiếp theo.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng rỗng: khởi tạo s = BoxStack(), gọi s.is_empty(), s.size(), s.peek(), s.pop() | is_empty() -> True, size() -> 0; peek() và pop() đều báo IndexError("ngăn xếp rỗng") | Đạt (đúng thông báo lỗi) |
| Chồng 1 thùng: s.push("A"), gọi s.peek(), s.pop(), s.is_empty() | peek() -> "A", pop() -> "A", sau đó is_empty() -> True | Đạt |
| Push sau khi đã pop: push("A"), push("B"), pop() -> "B", sau đó push("C"), pop(), pop() | Lần pop() kế tiếp trả về "C", lần cuối trả về "A" | Đạt |
| Peek liên tiếp hai lần: push("X"), push("Y"), gọi s.peek() 2 lần liên tiếp, kiểm tra s.size() | Cả 2 lần peek() đều trả về "Y", size() giữ nguyên là 2 | Đạt |

## 7. Đổi sang cài đặt bằng chuỗi nút (Linked List)

- Vị trí đặt đỉnh: Nên đặt đỉnh ở `head` (đầu danh sách liên kết).
- Lý do: Với danh sách liên kết đơn, thao tác chèn một nút mới vào đầu (`head`) và xóa nút ở đầu (`head`) đều chỉ mất O(1) (chỉ cần cập nhật con trỏ `head`). Nếu đặt đỉnh ở `tail`, mỗi lần `pop()` phải duyệt từ `head` đến nút kế cuối để cập nhật `tail`, làm giảm hiệu năng xuống O(n).
- Ảnh hưởng tới mã máy quét: Máy quét không cần sửa gì (nếu giữ nguyên giao diện lớp `BoxStack` với các phương thức `push`, `pop`, `peek`, `is_empty`, `size` và ngoại lệ `IndexError("ngăn xếp rỗng")`), vì cấu trúc lưu trữ bên trong được đóng gói hoàn toàn khỏi mã gọi bên ngoài.