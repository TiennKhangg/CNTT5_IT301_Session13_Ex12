# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code` | `code` (`str`), `max_uses` (`int`) | `str`: `"Đã thêm mã <CODE> (<max_uses> lượt)"` | - Mã đã tồn tại (kể cả viết khác kiểu, khoảng trắng): `"Mã đã tồn tại: <CODE>"`<br>- `max_uses <= 0`: `"Số lượt không hợp lệ: <max_uses>"` |
| `use` | `customer` (`str`), `code` (`str`) | `str`: `"Áp dụng <CODE> cho <CUSTOMER> (còn <n> lượt)"` | - Mã chưa có: `"Mã không tồn tại: <CODE>"`<br>- Khách đã dùng mã này (kể cả viết khác kiểu): `"<CUSTOMER> đã dùng mã <CODE>"`<br>- Mã hết lượt (`remaining == 0`): `"Mã <CODE> đã hết lượt"` |
| `remaining` | `code` (`str`) | `int`: số lượt còn lại (`>= 0`) của `<CODE>` | - Mã không tồn tại: `-1` |

## 2. Chạy tay `use` của kịch bản

Trước khi gọi `use`, `add_code("XANH50", 2)` đã thêm `"XANH50"` với `2` lượt; `add_code("xanh50 ", 5)` và `add_code("SANBAY", 0)` bị từ chối.

| Lệnh | Lượt còn lại `XANH50` | Các cặp `(khách, mã)` đã dùng | Thông báo |
|---|---|---|---|
| `use("KH001", "XANH50")` | `1` | `{("KH001", "XANH50")}` | `"Áp dụng XANH50 cho KH001 (còn 1 lượt)"` |
| `use("kh001", " xanh50")` | `1` | `{("KH001", "XANH50")}` | `"KH001 đã dùng mã XANH50"` |
| `use("KH002", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `"Áp dụng XANH50 cho KH002 (còn 0 lượt)"` |
| `use("KH003", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `"Mã XANH50 đã hết lượt"` |
| `use("KH003", "TET2026")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `"Mã không tồn tại: TET2026"` |

### Kịch bản riêng (3 khách, mã 2 lượt, xen kẽ dùng lại)

Kịch bản: `add_code("TET50", 2)`, sau đó gọi:
1. `use("KH1", "TET50")` -> Dự đoán: `"Áp dụng TET50 cho KH1 (còn 1 lượt)"`
2. `use("kh1 ", "tet50")` -> Dự đoán: `"KH1 đã dùng mã TET50"`
3. `use("KH2", "TET50")` -> Dự đoán: `"Áp dụng TET50 cho KH2 (còn 0 lượt)"`
4. `use("KH1", "TET50")` -> Dự đoán: `"KH1 đã dùng mã TET50"`
5. `use("KH3", "TET50")` -> Dự đoán: `"Mã TET50 đã hết lượt"`

Kết quả chạy thật khớp 100% với dự đoán.

## 3. Thiết kế dữ liệu, khóa tuple

- Để trả lời "mã còn mấy lượt" trong $O(1)$ trung bình: dùng `dict` (`self.remaining_uses`) ánh xạ `code` (đã chuẩn hóa) -> số lượt còn lại (`int`).
- Để trả lời "khách đã dùng mã này chưa" trong $O(1)$ trung bình: dùng `dict` (`self.used_by`) ánh xạ `code` -> `set` các `customer` đã dùng mã đó, hoặc dùng một `set` chứa các cặp `(customer, code)`.
- **Vì sao cặp `(khách, mã)` là `tuple`:** trong Python, phần tử của `set` (hoặc khóa của `dict`) bắt buộc phải **hashable** (bất biến). `tuple` chứa hai chuỗi `(customer, code)` là bất biến và hashable, còn `list` `[customer, code]` là mutable nên không thể băm để đưa vào `set` hay làm khóa `dict`.

## 4. Thứ tự kiểm tra

- Trong `use`, thứ tự kiểm tra bắt buộc là:
  1. Mã có tồn tại không (`code not in self.remaining_uses`)
  2. Khách đã dùng mã này chưa (`customer in self.used_by[code]`)
  3. Mã còn lượt không (`self.remaining_uses[code] <= 0`)
- **Ví dụ khi đổi thứ tự:**
  Giả sử mã `"A"` có `1` lượt. `KH1` dùng `"A"` thành công (lượt còn lại về `0`). Sau đó `KH1` gọi lại `use("KH1", "A")`:
  - Đúng thứ tự ("đã dùng" trước "hết lượt"): trả về `"KH1 đã dùng mã A"`.
  - Nếu đảo ngược ("hết lượt" trước "đã dùng"): sẽ trả về `"Mã A đã hết lượt"`, làm sai lệch thống kê lý do từ chối.

## 5. Chi phí nếu dùng `list`

- Nếu lưu danh sách khách đã dùng bằng `list` cho mỗi mã, phép kiểm tra `customer in used_list` tốn $O(k)$ với $k$ là số khách đã dùng mã đó.
- Với $100.000$ yêu cầu cho một mã $60.000$ lượt (80.000 khách), trong $60.000$ lượt đầu danh sách tăng dần từ $0$ lên $60.000$, và $40.000$ yêu cầu sau đều phải duyệt gần hết danh sách $60.000$ phần tử:
  - Số phép so sánh xấp xỉ $\frac{60.000 \times 60.000}{2} + 40.000 \times 60.000 \approx 4{,}2 \times 10^9$ (hơn 4 tỷ phép so sánh), chắc chắn vượt quá giới hạn 2 giây.
- Dùng `set` (bảng băm) giúp mỗi lần kiểm tra chỉ tốn $O(1)$ trung bình.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `add_code("XANH50", 2)`, `add_code(" xanh50", 9)`, `add_code("SANBAY", 0)` (Bẫy 4) | `"Đã thêm mã XANH50 (2 lượt)"`, `"Mã đã tồn tại: XANH50"`, `"Số lượt không hợp lệ: 0"` | Khớp |
| `use("KH001", "XANH50")`, `use("kh001 ", " xanh50")` (Bẫy 1, Bẫy 3) | `"Áp dụng XANH50 cho KH001 (còn 1 lượt)"`, `"KH001 đã dùng mã XANH50"` | Khớp |
| `add_code("A", 3)`, `add_code("B", 3)`, `use("KH1", "A")`, `use("KH1", "B")` (Bẫy 1: cùng khách khác mã) | Cả hai đều `"Áp dụng ..."` | Khớp |
| `add_code("A", 1)`, `use("KH1", "A")`, `use("KH2", "A")` (Bẫy 2: hết lượt) | `"Áp dụng A cho KH1 (còn 0 lượt)"`, `"Mã A đã hết lượt"`, `remaining("A") == 0` | Khớp |
| `use("KH1", "C")` (mã không tồn tại) | `"Mã không tồn tại: C"`, `remaining("C") == -1` | Khớp |
| `add_code("TET", 60000)` + 100.000 lần `use("KH%06d" % (i % 80000), "TET")` (Bẫy 5) | Xong `< 2s`, đúng 60.000 lần `"Áp dụng..."`, `remaining("TET") == 0` | Khớp (chạy trong ~0.1s) |

## 7. Độ phức tạp

Gọi $M$ là số mã khuyến mãi và $U$ là tổng số lượt áp dụng thành công (số cặp `(customer, code)` đã dùng).

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `normalize(text)` | $O(L)$ với $L$ là độ dài chuỗi `text` | $O(L)$ cho chuỗi mới sau `strip().upper()` |
| `add_code(code, max_uses)` | $O(1)$ trung bình (tra cứu và chèn `dict`) | $O(1)$ |
| `use(customer, code)` | $O(1)$ trung bình (tra cứu `dict` và `set`, thêm vào `set`) | $O(1)$ cho mỗi lần áp dụng thành công |
| `remaining(code)` | $O(1)$ trung bình (tra cứu `dict`) | $O(1)$ |
| Toàn bộ `PromoBook` | — | $O(M + U)$ để lưu `remaining_uses` và `used_by` |
