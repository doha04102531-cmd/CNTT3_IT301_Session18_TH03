# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch theo tiêu chí | Lựa chọn `"1"`, tiêu chí `"1"`, `"2"` hoặc `"3"` (`str`, bỏ khoảng trắng đầu/cuối) | Danh sách suất theo dạng `<stt>. <mã> \| <giờ> \| P<phòng> \| <phim> \| <ghế> ghế`, trả về từ `sorted` trên bản sao mới (**Bẫy 3** — không sửa lịch gốc; **Bẫy 5** — 20.000 suất xếp xong < 2s). | **Bẫy 1 (cùng 42 ghế):** `S03 (09:15, P2)` → `S06 (19:30, P1)` → `S01 (19:30, P3)`.<br>**Bẫy 2 (cùng giờ):** `S02 (P1)` trước `S03 (P2)`; `S06 (P1)` trước `S01 (P3)`.<br>**Tiêu chí sai** (khác `1`, `2`, `3`): `Lỗi: Tiêu chí phải là 1, 2 hoặc 3`. |
| 2. Đặt vé | `code`, `seats_text` (`str`) | Trừ ghế trống của suất tương ứng (không phân biệt hoa thường mã suất) và in `Đã đặt vé suất <MÃ>, còn <n> ghế` | **Mã không có:** `Lỗi: Không có suất <MÃ>`<br>**Bẫy 4 (suất 0 ghế):** `Lỗi: Suất <MÃ> đã hết vé`<br>**Số vé sai (`0`, âm, thập phân, rỗng, chữ, `> ghế trống`):** `Lỗi: Số vé phải từ 1 đến <ghế trống>` (không đổi số ghế). |
| 3. Xem suất còn vé | Lựa chọn `"3"` (`str`) | Các suất có `ghế trống > 0` xếp theo tiêu chí `"1"` (giờ tăng, phòng tăng). Suất đã về `0` ghế không còn hiện (**Bẫy 4**). | Khi không còn suất nào mở bán: `Không còn suất vé nào`. |
| 4. Thoát | Lựa chọn `"4"` (`str`) | In `Tạm biệt!` và thoát vòng lặp | **Menu chính sai** (khác `1`–`4`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

```text
shows <- make_shows()
LẶP vô hạn:
    show_menu()
    choice <- input("Chọn chức năng (1-4): ").strip()
    NẾU choice == "1":
        In "1. Theo giờ chiếu", "2. Nhiều ghế trống nhất", "3. Theo tên phim"
        criterion <- input("Chọn tiêu chí (1-3): ")
        THỬ:
            ordered_shows <- sort_shows(shows, criterion)
            show_rows(ordered_shows)
        BẮT ValueError AS error: In "Lỗi: {error}"
    NGƯỢC LẠI NẾU choice == "2":
        Đọc code, seats_text
        THỬ:
            booked_code, remaining <- book(shows, code, seats_text)
            In "Đã đặt vé suất {booked_code}, còn {remaining} ghế"
        BẮT ValueError AS error: In "Lỗi: {error}"
    NGƯỢC LẠI NẾU choice == "3":
        open_shows <- still_open(shows)
        NẾU open_shows rỗng: In "Không còn suất vé nào"
        NGƯỢC LẠI: show_rows(open_shows)
    NGƯỢC LẠI NẾU choice == "4":
        In "Tạm biệt!"
        THOÁT vòng lặp
    NGƯỢC LẠI:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4."
```

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

Với mỗi suất `show = [mã, phim, giờ, phòng, ghế_trống]`:
- **Tiêu chí `"1"` (giờ tăng, phòng tăng):** `(show[2], show[3])`
- **Tiêu chí `"2"` (ghế trống giảm, giờ tăng, phòng tăng):** `(-show[4], show[2], show[3])`
- **Tiêu chí `"3"` (tên phim A-Z, giờ tăng):** `(show[1], show[2])`

**Cách Python so sánh hai tuple:** so sánh **từng phần tử từ trái sang phải** (kiểu từ điển). Tại vị trí đầu tiên hai phần tử khác nhau, tuple nào có giá trị nhỏ hơn thì đứng trước. Khi chỉ muốn giảm dần ở một trường (ghế trống), ta **đổi dấu trường đó** (`-show[4]`) để giữ nguyên thứ tự tăng dần cho các trường phụ phía sau.

### Chạy tay tiêu chí `"2"` trên 6 suất mẫu

| Suất (theo thứ tự gốc) | Khóa `(-ghế, giờ, phòng)` |
|---|---|
| `S01` (`Lật Mặt 8`, `19:30`, `P3`, `42`) | `(-42, "19:30", 3)` |
| `S02` (`Doraemon`, `09:15`, `P1`, `120`) | `(-120, "09:15", 1)` |
| `S03` (`Lật Mặt 8`, `09:15`, `P2`, `42`) | `(-42, "09:15", 2)` |
| `S04` (`Mai`, `21:50`, `P1`, `0`) | `(0, "21:50", 1)` |
| `S05` (`Doraemon`, `14:00`, `P2`, `80`) | `(-80, "14:00", 2)` |
| `S06` (`Mai`, `19:30`, `P1`, `42`) | `(-42, "19:30", 1)` |

Xếp khóa tăng dần (`-120 < -80 < -42 < 0`; trong nhóm `-42`: `"09:15" < "19:30"`, và khi cùng `"19:30"`: `1 < 3`):

1. `S02`: `(-120, "09:15", 1)` — `120` ghế
2. `S05`: `(-80, "14:00", 2)` — `80` ghế
3. `S03`: `(-42, "09:15", 2)` — `42` ghế, `09:15`
4. `S06`: `(-42, "19:30", 1)` — `42` ghế, `19:30`, `P1`
5. `S01`: `(-42, "19:30", 3)` — `42` ghế, `19:30`, `P3`
6. `S04`: `(0, "21:50", 1)` — `0` ghế

Thứ tự kết quả: `['S02', 'S05', 'S03', 'S06', 'S01', 'S04']`. Lịch gốc vẫn giữ nguyên `['S01', 'S02', 'S03', 'S04', 'S05', 'S06']`.

## 4. Vì sao reverse=True sai

Nếu dùng khóa `(ghế trống, giờ, phòng)` kèm `reverse=True`, Python sẽ **đảo ngược toàn bộ kết quả so sánh của cả tuple** — tức là đảo luôn chiều của `giờ` và `phòng` thành **giảm dần**:

- `S01`: `(42, "19:30", 3)` ← lớn nhất theo tuple nên bị xếp đầu nhóm 42 ghế
- `S06`: `(42, "19:30", 1)`
- `S03`: `(42, "09:15", 2)` ← nhỏ nhất theo tuple nên bị đẩy xuống cuối nhóm 42 ghế

Kết quả sai cụ thể là: `['S02', 'S05', 'S01', 'S06', 'S03', 'S04']` — ở nhóm 42 ghế hiện **`S01 (19:30, P3)` → `S06 (19:30, P1)` → `S03 (09:15, P2)`** (giờ muộn trước, phòng lớn trước), ngược hẳn yêu cầu đúng là **`S03` → `S06` → `S01`**.

## 5. Big-O, sorted và list.sort()

- **Độ phức tạp của `sort_shows`:** gọi `sorted` một lần dùng thuật toán **Timsort** của Python:
  - Thời gian trung bình và xấu nhất: **$O(n \log n)$** (tốt nhất $O(n)$ khi dữ liệu đã có thứ tự). Với $n = 20.000$ suất, thực hiện rất nhanh (chỉ vài chục mili-giây).
  - Bộ nhớ phụ: **$O(n)$** (lưu list kết quả mới và bộ nhớ tạm của Timsort).
- **Khác nhau giữa `sorted()` và `list.sort()`:**
  - `sorted(iterable, key=...)` **tạo và trả về một list mới** đã xếp, **không làm thay đổi** `iterable` gốc → phù hợp yêu cầu "không sửa lịch gốc".
  - `list.sort(key=...)` sắp xếp **tại chỗ (in-place)**, làm thay đổi trực tiếp list gốc và trả về **`None`** (quy ước của Python nhằm nhắc người lập trình rằng hàm đã biến đổi dữ liệu đầu vào chứ không tạo bản sao mới).
