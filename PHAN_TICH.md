# Phân tích lỗi: chồng thùng hàng trên kệ

## 1. Chạy tay kịch bản (mã hiện tại)

| Thao tác | `_items` sau thao tác | Trả về |
|---|---|---|
| `push("TH01")` | `["TH01"]` | `None` |
| `push("TH02")` | `["TH01", "TH02"]` | `None` |
| `push("TH03")` | `["TH01", "TH02", "TH03"]` | `None` |
| `peek()` | `["TH01", "TH02", "TH03"]` | `"TH01"` |
| `pop()` | `["TH02", "TH03"]` | `"TH01"` |
| `size()` | `["TH02", "TH03"]` | `2` |
| `peek()` | `["TH02", "TH03"]` | `"TH02"` |
| `pop()` | `["TH03"]` | `"TH02"` |
| `pop()` | `[]` | `"TH03"` |
| `is_empty()` | `[]` | `True` |
| `peek()` (rỗng) | `[]` | `IndexError: list index out of range` |

Trong mã hiện tại, thùng ở chỉ số `0` (`"TH01"` — thùng đặt đầu tiên ở đáy) bị coi là "trên cùng".

## 2. Đỉnh ở đầu hay cuối list; `push` và `pop`

- Mã hiện tại **không thống nhất đầu làm việc**: `push` gọi `append` (đặt vào **cuối** list), trong khi `pop` gọi `pop(0)` và `peek` đọc `_items[0]` (lấy/xem ở **đầu** list).
- `push` và `pop` đang làm việc ở **hai đầu đối diện** (thành hàng đợi FIFO).
- **Điều kiện để có "vào sau, ra trước" (LIFO):** `push`, `pop`, `peek` phải thao tác ở **cùng một đầu** của cấu trúc dữ liệu (với list Python là **cuối list** để cả `append` và `pop()` đều đạt $O(1)$).

## 3. Số tham chiếu dịch; Big-O trước và sau khi sửa

- Với chồng $n$ thùng, `self._items.pop(0)` xóa phần tử đầu nên phải **dịch $n - 1$ tham chiếu** phía sau sang trái 1 ô.
- Khi lấy hết cả chồng $n$ thùng bằng `pop(0)`, tổng số tham chiếu phải dịch là:
  $$(n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n - 1)}{2}$$
- **Big-O:**
  - **Trước khi sửa (`pop(0)`):** mỗi lần `pop()` là $O(n)$, lấy hết $n$ thùng là **$O(n^2)$**.
  - **Sau khi sửa (`pop()` ở cuối):** mỗi lần `pop()` là $O(1)$, lấy hết $n$ thùng là **$O(n)$**.

## 4. `peek` trên chồng rỗng

- **Nguyên nhân:** `peek()` truy cập trực tiếp `self._items[0]` mà không kiểm tra chồng rỗng, nên khi `_items` rỗng Python ném `IndexError("list index out of range")`.
- **Sửa theo đặc tả:**
  ```python
  def peek(self):
      if self.is_empty():
          raise IndexError("ngăn xếp rỗng")
      return self._items[-1]
  ```

## 5. Các thứ tự lấy ra có thể với 3 thùng

Khi xếp theo thứ tự `TH01`, `TH02`, `TH03` và có thể xếp/lấy xen kẽ, có **5** thứ tự lấy ra hợp lệ (số Catalan $C_3 = 5$):

1. `TH01, TH02, TH03` (`push(TH01), pop, push(TH02), pop, push(TH03), pop`)
2. `TH01, TH03, TH02` (`push(TH01), pop, push(TH02), push(TH03), pop, pop`)
3. `TH02, TH01, TH03` (`push(TH01), push(TH02), pop, pop, push(TH03), pop`)
4. `TH02, TH03, TH01` (`push(TH01), push(TH02), pop, push(TH03), pop, pop`)
5. `TH03, TH02, TH01` (`push(TH01), push(TH02), push(TH03), pop, pop, pop`)

*(Chỉ có `TH03, TH01, TH02` là không thể xảy ra.)*

**Thứ tự `TH01, TH02, TH03` có xảy ra được không?** **Có** — xảy ra khi nhân viên xếp mỗi thùng lên rồi lấy ra ngay trước khi xếp thùng tiếp theo.

## 6. Bộ dữ liệu thử

| Trường hợp | Dữ liệu / thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| Chồng rỗng | `s = BoxStack()`, gọi `s.is_empty()`, `s.size()`, `s.peek()`, `s.pop()` | `True`, `0`, `IndexError("ngăn xếp rỗng")`, `IndexError("ngăn xếp rỗng")` | Đạt như mong đợi |
| Chồng 1 thùng | `s.push("TH01")`, gọi `s.peek()`, `s.pop()`, `s.is_empty()` | `"TH01"`, `"TH01"`, `True` | Đạt như mong đợi |
| `push` sau khi `pop` | `push("TH01")`, `push("TH02")`, `pop()`, `push("TH09")`, `peek()` | `pop()` trả `"TH02"`, `peek()` trả `"TH09"` | Đạt như mong đợi |
| `peek` liên tiếp 2 lần | `push("TH01")`, `push("TH02")`, gọi `s.peek()` hai lần và `s.size()` | Cả hai lần trả `"TH02"`, `s.size() == 2` | Đạt như mong đợi |

## 7. Cài đặt bằng chuỗi nút (`head` hay `tail`)

- Nếu đổi sang cài ngăn xếp bằng danh sách liên kết đơn, **đỉnh nên đặt ở `head`**. Vì cả chèn đầu (`push`) và xóa đầu (`pop`) ở `head` đều thực hiện trong **$O(1)$** (nếu đặt đỉnh ở `tail`, khi `pop()` ở danh sách liên kết đơn phải duyệt từ `head` để tìm node đứng trước `tail`, tốn $O(n)$).
- **Máy quét có phải sửa gì không?** **Không**, vì máy quét chỉ gọi giao diện công khai của `BoxStack` (`push`, `pop`, `peek`, `is_empty`, `size` và bắt `IndexError("ngăn xếp rỗng")`) mà không phụ thuộc vào cấu trúc lưu trữ bên trong.
