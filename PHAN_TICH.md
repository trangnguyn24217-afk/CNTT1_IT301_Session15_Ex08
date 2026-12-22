# PHÂN TÍCH LỖI BỘ CHỌN CÁCH XẾP

## 1. Chạy tay `count_out_of_order` (mã cũ) trên `[75, 99, 99, 129, 149]`

n = 5, vòng cũ `for k in range(len(prices))` cho k = 0..4.

| k | Cặp so `prices[k] >= prices[k + 1]` | Kết quả | count |
|---|---|---|---|
| 0 | 75 >= 99 | Sai | 0 |
| 1 | 99 >= 99 | **Đúng** (giá bằng nhau bị tính là lệch) | 1 |
| 2 | 99 >= 129 | Sai | 1 |
| 3 | 129 >= 149 | Sai | 1 |
| 4 | 149 >= `prices[5]` | **IndexError**: list chỉ có chỉ số 0..4 | — |

Lỗi xảy ra ở **k = 4**. List 5 phần tử chỉ có 4 cặp kề nhau, nên vòng phải dừng ở k = n − 2 = 3, tức `range(len(prices) - 1)`.

## 2. Nếu chỉ sửa phạm vi vòng lặp

Với `[75, 99, 99, 129, 149]`, vòng chạy k = 0..3 và đếm được **1** cặp lệch (cặp 99, 99 ở k = 1). `choose_algorithm` trả về **"Gần xếp xong: Insertion sort"**, trong khi list đã xếp.

Dòng gây lỗi: `if prices[k] >= prices[k + 1]:`. Dấu `>=` tính cả hai giá bằng nhau. Theo đặc tả (và điều kiện `>` của Bubble sort), giá bằng nhau là đúng thứ tự, nên phải dùng `>`.

## 3. List `[120]`

- `bad = 0` (không có cặp nào), `len(prices) - 1 = 0`.
- Mã cũ xét `bad == len(prices) - 1` **trước** `bad == 0`, nên 0 == 0 đúng và trả **"Xếp ngược: đảo list"**.
- Với list một phần tử, hai điều kiện "0 cặp lệch" và "mọi cặp đều lệch" cùng đúng. Thứ tự xét quyết định kết quả.

**Cách sửa:** đổi thứ tự hai nhánh `if`, xét `bad == 0` trước, đúng thứ tự trong đặc tả. Không cần thêm nhánh riêng cho list một phần tử. List rỗng cũng rơi vào nhánh này (`bad = 0`).

## 4. Tổng số lỗi và dữ liệu nhỏ nhất làm lộ lỗi

| # | Lỗi | Dòng | Dữ liệu nhỏ nhất | Mã cũ cho ra | Đúng |
|---|---|---|---|---|---|
| 1 | Vòng chạy quá một bước | `for k in range(len(prices))` | `[120]` (list rỗng không lộ vì vòng không chạy) | `IndexError` | 0 |
| 2 | `>=` tính cả giá bằng nhau | `if prices[k] >= prices[k + 1]` | `[99, 99]` | 1 cặp lệch → "Xếp ngược: đảo list" (sau khi sửa lỗi 1) | 0 → "Đã xếp" |
| 3 | Xét "xếp ngược" trước "đã xếp" | `if bad == len(prices) - 1` đứng đầu | `[120]` | "Xếp ngược: đảo list" (sau khi sửa lỗi 1) | "Đã xếp" |

Có **3 lỗi**. Lỗi 1 che hai lỗi còn lại, vì chương trình sập trước khi kịp in gợi ý.

## 5. List xếp ngược n phần tử

- Có **n − 1** cặp lệch: mọi cặp kề nhau đều sai thứ tự.
- Bubble sort trên list xếp ngược tốn n(n − 1)/2 phép so sánh và cũng chừng ấy lần đổi chỗ. Với n = 1.000: 1.000 × 999 / 2 = **499.500** phép so sánh.
- Đảo list chỉ cần n/2 = **500** lần đổi chỗ, **0** phép so sánh, tức O(n) so với O(n²). Khi đã biết chắc list ngược hoàn toàn, chạy Bubble sort là phí gần 1.000 lần công.

## 6. Chi phí đo trước có đáng không

- `count_out_of_order` duyệt mỗi cặp kề nhau đúng một lần: **n − 1** phép so sánh.
- Insertion sort trên list gần xếp xong tốn cỡ n phép so sánh. Ví dụ `[75, 129, 99, 149, 199]` tốn 5. Như vậy đo trước cộng thêm khoảng gấp đôi số phép so với trường hợp này.
- Dù vậy vẫn **đáng**, vì:
  - Đo trước là O(n), cùng bậc với Insertion sort trên list gần xếp.
  - Nó tránh được trường hợp xấu: list xếp ngược (O(n²) nếu xếp bằng Insertion, nay chỉ đảo O(n)) và list đã xếp (bỏ qua hẳn việc xếp, không ghi dữ liệu).
  - Với list xáo trộn, n − 1 phép so là nhỏ so với n log n của `sorted()`.

## 7. List có 1 cặp lệch mà Insertion sort vẫn tốn nhiều

`[2, 3, 4, 5, 6, 1]` (n = 6): chỉ có 1 cặp lệch (6, 1), nên bộ chọn gợi ý "Gần xếp xong: Insertion sort".

Insertion sort tốn **9** phép so sánh:
- 4 lượt đầu, mỗi lượt 1 lần so.
- Lượt cuối, key = 1 phải so với 6, 5, 4, 3, 2 (5 lần) rồi mới dừng vì `j < 0`.

Con số này gần gấp đôi n − 1 = 5. Lý do: số cặp lệch chỉ cho biết có bao nhiêu chỗ "gãy", không cho biết phần tử lệch phải đi xa bao nhiêu. Phần tử nhỏ nhất đứng cuối phải dịch qua cả list. Dù vậy chi phí vẫn ở mức O(n) cho mỗi phần tử lệch, còn chấp nhận được với 1–2 cặp lệch.

## 8. Sáu bộ dữ liệu thử

| Bộ dữ liệu | Mong đợi (cặp lệch · gợi ý) | Kết quả thật khi chạy |
|---|---|---|
| `[]` | 0 · Đã xếp: không cần xếp | 0 · Đã xếp: không cần xếp |
| `[120]` | 0 · Đã xếp: không cần xếp | 0 · Đã xếp: không cần xếp |
| `[99, 99]` (hai phần tử bằng nhau) | 0 · Đã xếp: không cần xếp | 0 · Đã xếp: không cần xếp |
| `[129, 99]` (hai phần tử giảm dần) | 1 · Xếp ngược: đảo list | 1 · Xếp ngược: đảo list |
| `[75, 99, 99, 129, 149]` (giá trùng, đã xếp) | 0 · Đã xếp: không cần xếp | 0 · Đã xếp: không cần xếp |
| `[259, 99, 389, 149, 459, 129]` (xáo trộn) | 3 · Xáo trộn: sorted() | 3 · Xáo trộn: sorted() |

`[129, 99]` có 1 cặp lệch, đồng thời là "mọi cặp đều lệch". Đặc tả xét "xếp ngược" trước "1–2 cặp lệch", nên kết quả đúng là "đảo list".

## 9. Kết quả sau khi sửa

Ba thay đổi trong mã:
- vòng lặp `range(len(prices) - 1)`;
- so sánh `>` thay cho `>=`;
- xét `bad == 0` trước `bad == len(prices) - 1`.

`python chon_cach_xep.py` in đúng bảng yêu cầu:

```
[75, 99, 99, 129, 149] -> 0 | Đã xếp: không cần xếp
[75, 129, 99, 149, 199] -> 1 | Gần xếp xong: Insertion sort
[459, 389, 259, 149, 99] -> 4 | Xếp ngược: đảo list
[259, 99, 389, 149, 459, 129] -> 3 | Xáo trộn: sorted()
[120] -> 0 | Đã xếp: không cần xếp
[] -> 0 | Đã xếp: không cần xếp
```