# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì

| Hàm | Vị trí bộ đếm | Thực ra đếm |
|---|---|---|
| `selection_sort_dem` | Sau vòng lặp `j`, trước hoán đổi `a[i], a[min_index]` | Số lượt ngoài `i` (bằng $n - 1 = 4$ với $n = 5$) |
| `bubble_sort_dem` | Bên trong `if a[j] > a[j + 1]:` | Số lần đổi chỗ (hoán đổi) phần tử |
| `insertion_sort_dem` | Bên trong `while j >= 0 and a[j] > key:` | Số lần dịch phần tử sang phải |

## 2. Selection trên list đã xếp

Với list 5 phần tử `[12, 18, 25, 31, 40]`:
- Lượt `i = 0`: vòng `j` chạy `4` lần (`j = 1, 2, 3, 4`).
- Lượt `i = 1`: vòng `j` chạy `3` lần (`j = 2, 3, 4`).
- Lượt `i = 2`: vòng `j` chạy `2` lần (`j = 3, 4`).
- Lượt `i = 3`: vòng `j` chạy `1` lần (`j = 4`).
- Tổng số phép so sánh thật: $4 + 3 + 2 + 1 = 10 = \frac{n(n - 1)}{2}$.

## 3. Bubble trên list gần xếp xong

Dữ liệu: `[12, 25, 18, 31, 40]`:
- Lượt `i = 0`:
  - `(12, 25)` -> không đổi
  - `(25, 18)` -> **đổi chỗ** (`swapped = True`)
  - `(25, 31)` -> không đổi
  - `(31, 40)` -> không đổi
- Lượt `i = 1`:
  - `(12, 18)` -> không đổi
  - `(18, 25)` -> không đổi
  - `(25, 31)` -> không đổi
  - `swapped == False` -> dừng sớm.
- Số phép so sánh thật: `7` (4 lần ở lượt 0 + 3 lần ở lượt 1).
- Số mã cũ báo: `1` (chỉ đếm 1 lần đổi chỗ `(25, 18)`).

## 4. Insertion trên list gần xếp xong

Dữ liệu: `[12, 25, 18, 31, 40]`:
- `i = 1` (`key = 25`): so `a[0]=12 > 25` (sai) -> dừng ở `else: break` (lối ra so sánh phần tử).
- `i = 2` (`key = 18`): so `a[1]=25 > 18` (đúng, dịch), sau đó so `a[0]=12 > 18` (sai) -> dừng ở `else: break`.
- `i = 3` (`key = 31`): so `a[2]=25 > 31` (sai) -> dừng ở `else: break`.
- `i = 4` (`key = 40`): so `a[3]=31 > 40` (sai) -> dừng ở `else: break`.
- Lần so làm vòng dừng **có** được đếm (tổng `5` phép so sánh: 1 + 2 + 1 + 1).

## 5. Vì sao dòng xếp ngược trùng số đúng

Với list xếp ngược `[40, 31, 25, 18, 12]`, mọi cặp kề nhau đều nghịch thế nên số lần đổi chỗ của Bubble sort và số lần dịch của Insertion sort đều bằng đúng tổng số phép so sánh $\frac{n(n - 1)}{2} = 10$.

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Dữ liệu | Selection | Bubble | Insertion | Thuật toán nên dùng |
|---|---|---|---|---|
| đã xếp | 10 | 4 | 4 | Insertion sort (hoặc Bubble có cờ) |
| gần xếp xong | 10 | 7 | 5 | Insertion sort |
| xáo trộn | 10 | 9 | 8 | Insertion sort (với list nhỏ); thực tế nên dùng Timsort/Quicksort |
| xếp ngược | 10 | 10 | 10 | Không nên dùng cả 3 cho list lớn (đều $O(n^2)$) |

## 7. Đếm thêm j >= 0

- Nếu đếm thêm điều kiện `j >= 0` trong `while`, số đếm sẽ tăng thêm (cụ thể ở `insertion_sort_dem`, mỗi lần `j` giảm tới `-1` hoặc gặp phần tử nhỏ hơn/bằng sẽ có thêm phép kiểm tra `j >= 0` trước khi `break`).
- Kết luận **"gấp đôi `n` thì số đếm gấp bao nhiêu lần" không đổi**: bậc tiệm cận vẫn là $O(n^2)$ ở trường hợp xấu/trung bình (gấp khoảng 4 lần khi $n$ gấp đôi) và $O(n)$ ở trường hợp tốt của Insertion sort (gấp khoảng 2 lần).

## 8. Bộ dữ liệu thử

| Dữ liệu | Selection | Bubble | Insertion |
|---|---|---|---|
| List rỗng `[]` | 0 | 0 | 0 |
| Một phần tử `[7]` | 0 | 0 | 0 |
| 100 phần tử đã xếp `list(range(100))` | 4950 | 99 | 99 |
| 100 phần tử xếp ngược `list(range(100, 0, -1))` | 4950 | 4950 | 4950 |
```[cite: 13, 15, 16, 17]