# Phân tích và thiết kế: tiền điện bậc thang

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | `sub` (`"1"` hoặc `"2"`), `code` (`str`, khi chọn `2`) | `1`: in từng hộ `<MÃ> \| <Tên> \| <kWh> kWh \| <tiền>`; `2`: in từng dòng `Bậc <i>: <kWh> kWh = <tiền>` | Không dùng điện (`0 kWh`): `Tháng này không dùng điện.`; Mã không có: `Lỗi: Không có khách hàng <MÃ>`; Menu phụ sai: `Lựa chọn không hợp lệ.` |
| 2 | `code` (`str`), `reading_text` (`str`) | `Đã ghi <MÃ>: <kWh> kWh, <tiền>.` | Mã không có: `Lỗi: Không có khách hàng <MÃ>`; Chỉ số sai (`1o0`, `-5`): `Lỗi: Chỉ số phải là số nguyên không âm`; Chỉ số mới `<` cũ: `Lỗi: Chỉ số mới không được nhỏ hơn chỉ số cũ (<cũ>)` (dữ liệu giữ nguyên) |
| 3 | Không có (dùng `customers`) | `Tổng tiền điện cả tổ: <tiền>` | Danh sách rỗng: tổng tiền `0đ` |
| 4 | Không có (dùng `customers`) | `Dùng nhiều nhất: <MÃ> - <Tên> (<kWh> kWh)` (bằng nhau lấy hộ đứng trước) | Danh sách rỗng: `Chưa có hộ nào.` |
| Menu | `choice` (`str`) | `"1"`..`"4"` gọi chức năng; `"5"` in `Đã chốt sổ ghi điện. Tạm biệt!` và thoát | Nhập sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `customers = make_customers()`.
2. Lặp `while True`:
   - In menu 1–5 (`show_menu()`) và đọc `choice`.
   - `1` → gọi `view_menu(customers)`: menu phụ `1` (tất cả hộ) hoặc `2` (tìm hộ theo mã chuẩn hóa, nếu `usage == 0` in `Tháng này không dùng điện.`, ngược lại in `breakdown`).
   - `2` → đọc mã và chỉ số mới, gọi `update_reading` trong `try...except ValueError` rồi in kết quả hoặc `Lỗi: <thông báo>`.
   - `3` → gọi `total_bill(customers, TIERS)` và in tổng tiền.
   - `4` → gọi `top_user(customers)` và in hộ tiêu thụ nhiều nhất.
   - `5` → in `Đã chốt sổ ghi điện. Tạm biệt!` và `break`.
   - Khác `1–5` → báo lỗi lựa chọn và lặp lại.

## 3. Bốn hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `bill` | `kwh <= 0` hoặc `not tiers` → `0`; `limit is None` hoặc `kwh <= limit` → `kwh * price` | `limit * price + bill(kwh - limit, tiers[1:])` | `tiers[1:]` giảm số bậc đi `1` và `kwh` giảm đi `limit`, tối đa `6` bậc là chạm cơ sở |
| `breakdown` | `kwh <= 0` hoặc `not tiers` → `[]` | Lấy `used = kwh` nếu `limit is None` hoặc `kwh <= limit` else `limit`; trả `[(level, used, used * price)] + breakdown(kwh - used, tiers[1:], level + 1)` | Mỗi tầng bớt 1 bậc (`tiers[1:]`) và giảm `kwh` còn lại đến `0` hoặc hết bậc |
| `total_bill` | `not customers` → `0` | `bill(usage(customers[0]), tiers) + total_bill(customers[1:], tiers)` | Danh sách `customers[1:]` ngắn dần đi `1` hộ mỗi tầng nên chắc chắn về `[]` |
| `top_user` | `not customers` → `None`; `len(customers) == 1` → `customers[0]` | `rest_top = top_user(customers[1:])`; so `usage(customers[0]) >= usage(rest_top)` để trả người đứng trước khi bằng | Danh sách `customers[1:]` giảm `1` phần tử mỗi tầng cho đến khi còn `1` phần tử |

Chạy tay `bill(230, TIERS)`:

| Tầng | kWh còn lại | Bậc | kWh tính ở bậc | Tiền bậc |
|---|---|---|---|---|
| 1 | `230` | Bậc 1 (`limit=50`, `1893đ`) | `50` | `94.650đ` |
| 2 | `180` | Bậc 2 (`limit=50`, `1956đ`) | `50` | `97.800đ` |
| 3 | `130` | Bậc 3 (`limit=100`, `2271đ`) | `100` | `227.100đ` |
| 4 | `30` | Bậc 4 (`limit=100`, `2860đ`) | `30` (cơ sở: `30 <= 100`) | `85.800đ` |

Tổng cộng quay lên: `85.800 + 227.100 + 97.800 + 94.650 = 505.350đ`.

## 4. Độ sâu đệ quy

- **Độ sâu đệ quy của `bill` (và `breakdown`):** Phụ thuộc vào **số bậc giá điện** (`len(TIERS) = 6`), **không** phụ thuộc vào số `kWh` (kể cả `100.000 kWh` cũng chỉ tốn tối đa `6` tầng gọi).
- **Độ sâu đệ quy của `total_bill` (và `top_user`):** Phụ thuộc tuyến tính vào **số hộ dân** `n` (cần `n + 1` tầng cho `total_bill` và `n` tầng cho `top_user`).
- **Nếu tổ có `2.000` hộ:** Cả `total_bill` và `top_user` cần khoảng `2.000` tầng đệ quy, vượt quá giới hạn ngăn xếp mặc định của Python (~`1.000` tầng) và sẽ gặp lỗi **`RecursionError: maximum recursion depth exceeded`** (khi đó ngoài thực tế cần chuyển sang vòng lặp thay vì đệ quy).
