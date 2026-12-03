# Phân tích lỗi: bảng giá cước theo km

## 1. `last()` với bảng 4 mức
- Với bảng có 4 mức giá (`size()` trả về `4`), `last()` hiện đang gọi `self.get(self.size())`, tức là gọi `get(4)`.
- Chỉ số `4` **không hợp lệ** theo đặc tả, vì với `n = 4` phần tử, phạm vi chỉ số hợp lệ chỉ từ `0` đến `size() - 1` (tức `0` đến `3`). Phần tử cuối cùng nằm ở chỉ số `size() - 1` (tức `3`).
- **Cách sửa:** Trong `last()`, nếu bảng rỗng (`self.size() == 0`) có thể cân nhắc xử lý (ví dụ báo `IndexError("Chỉ số ngoài phạm vi bảng giá")` hoặc tùy đặc tả; với bảng không rỗng thì gọi `return self.get(self.size() - 1)`).

## 2. Điều kiện trong `_check`; vì sao lỗi là `list index out of range`
- Điều kiện hiện tại `if i < 0 or i > self.size():` cho qua mọi chỉ số nguyên `i` thỏa mãn `0 <= i <= self.size()` (với bảng 4 mức là `0, 1, 2, 3, 4`).
- So với đặc tả (`0` đến `size() - 1`), chỉ số `i == self.size()` (ví dụ `i = 4` khi `size() = 4`) bị cho qua sai.
- **Vì sao lỗi nhận được là `IndexError: list index out of range` thay vì thông báo của đặc tả?**
  Khi gọi `table.last()` trên bảng 4 mức, `last()` gọi `self.get(4)`. Do `4 > self.size()` (`4 > 4` là `False`), `_check(4)` không ném ngoại lệ của đặc tả. Sau đó `get(4)` thực hiện `return self._data[4]`, vượt quá giới hạn danh sách 4 phần tử (`0..3`) nên Python tự ném ra `IndexError: list index out of range`.

| Chỉ số | Đặc tả | `_check` của mã hiện tại |
| :--- | :--- | :--- |
| `-1` | Không hợp lệ (báo `IndexError: Chỉ số ngoài phạm vi bảng giá`) | Không hợp lệ (bị chặn bởi `i < 0`) |
| `3` | Hợp lệ (phần tử thứ 4, cuối bảng 4 mức) | Hợp lệ (`0 <= 3 <= 4`) |
| `4` | Không hợp lệ (báo `IndexError: Chỉ số ngoài phạm vi bảng giá`) | **Bị cho qua sai** (`4 > 4` là `False`) |

## 3. `_data` và `size()` sau `set(1, 11000)`
- Từ `_data` ban đầu `[12000, 10000, 9000, 8000]`, sau khi gọi `table.set(1, 11000)` ở mã hiện tại:
  - `_data` trở thành `[12000, 11000, 10000, 9000, 8000]`.
  - `size()` trả về `5` (tăng thêm 1 mức thay vì giữ nguyên `4`).
- **Thao tác gây ra:** `self._data.insert(i, value)` thay vì gán đè tại chỗ `self._data[i] = value`.
- **Số tham chiếu dịch và Big-O:** Với danh sách có `n` phần tử và chèn tại chỉ số `i`, `insert(i, value)` dịch `n - i` tham chiếu sang phải (với `n = 4, i = 1`, dịch `4 - 1 = 3` tham chiếu: `10000`, `9000`, `8000`). Độ phức tạp thời gian là **$O(n)$** (cụ thể $O(n - i)$, trường hợp xấu nhất $O(n)$).

## 4. Big-O sau khi sửa

| Thao tác | Big-O | Giải thích ngắn gọn |
| :--- | :--- | :--- |
| `get` | $O(1)$ | Kiểm tra biên và truy cập trực tiếp theo chỉ số `self._data[i]` |
| `set` | $O(1)$ | Kiểm tra biên và gán trực tiếp tại chỗ `self._data[i] = value` |
| `size` | $O(1)$ | `len(self._data)` trong Python lưu sẵn độ dài list nên tốn $O(1)$ |
| `last` | $O(1)$ | Gọi `self.get(self.size() - 1)`, gồm `size()` là $O(1)$ và `get()` là $O(1)$ |

## 5. Vì sao không đọc thẳng `_data`
- Vi phạm tính đóng gói và nguyên tắc tách biệt **ADT** khỏi **cấu trúc dữ liệu**: các màn hình/nhóm khác phụ thuộc trực tiếp vào chi tiết cài đặt nội bộ (`_data` là `list` và quy ước đánh chỉ số âm của Python).
- Nếu sau này đổi cấu trúc lưu trữ nội bộ (hoặc đổi cách xử lý bảng rỗng/ngoài phạm vi), mã gọi thẳng `table._data[-1]` dễ bị lỗi hoặc sai nghiệp vụ, đồng thời không tận dụng được lớp kiểm soát tập trung của `FareTable`.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| :--- | :--- | :--- |
| Bảng 1 mức: `FareTable([15000])`, gọi `last()` và `size()` | `last()` trả về `15000`, `size()` trả về `1` | Đạt (`15000`, `1`) |
| Chỉ số bằng `size()`: bảng 4 mức, gọi `get(4)` và `set(4, 1000)` | Cả hai đều ném `IndexError` với thông báo `"Chỉ số ngoài phạm vi bảng giá"` | Đạt |
| Chỉ số âm: bảng 4 mức, gọi `get(-1)` | Ném `IndexError` với thông báo `"Chỉ số ngoài phạm vi bảng giá"` | Đạt |
| Sửa giá mức cuối: bảng 4 mức `[12000, 10000, 9000, 8000]`, gọi `set(3, 7500)` | Các mức giá là `[12000, 10000, 9000, 7500]`, `last()` trả về `7500`, `size()` giữ nguyên `4` | Đạt |
