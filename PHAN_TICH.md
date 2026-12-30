# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

Với dữ liệu mẫu `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`:

```text
prefix = [0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]
chỉ số:   0   1   2    3    4    5    6    7    8    9   10
```

Với câu hỏi **"ngày 3 đến 5"**:

- Mã hiện tại tính `prefix[5] - prefix[3] = 266 - 131 = 135` (triệu đồng).
- Thực chất phép trừ này là tổng của `revenue[3:5]`, tức chỉ cộng **ngày 4 và ngày 5** (`60 + 75 = 135`), bị thiếu doanh thu **ngày 3** (`51`).
- Kết quả đúng phải là `prefix[5] - prefix[2] = 266 - 80 = 186` (`51 + 60 + 75 = 186`).

## 2. Đổi ngày sang vị trí

Vì ngày đếm từ `1` nên ngày `d` nằm ở chỉ số `d - 1` trong `revenue`; do khoảng chọn gồm cả hai đầu và lát cắt `revenue[lo:hi]` không gồm `hi`, ta có:

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[2:5]` (`lo = 2`, `hi = 5`) | `prefix[5] - prefix[2]` |
| ngày first_day đến last_day | `revenue[first_day - 1 : last_day]` (`lo = first_day - 1`, `hi = last_day`) | `prefix[last_day] - prefix[first_day - 1]` |

## 3. Khoảng một ngày

- Trong mã hiện tại, với khoảng một ngày `(d, d)`, hàm tính `prefix[d] - prefix[d] = 0` (tương ứng đoạn rỗng `revenue[d:d]`), nên mọi khoảng một ngày đều trả về `0`.
- Sau khi sửa:
  - `period_total(prefix, 1, 1)` trừ **`prefix[1] - prefix[0] = 42 - 0 = 42`**.
  - Tổng quát với ngày `d`: `prefix[d] - prefix[d - 1] = revenue[d - 1]`.

## 4. Không truy cập ngoài mảng

- `prefix` có độ dài `n + 1` (với `n = len(revenue)`), nên các chỉ số hợp lệ nằm trong đoạn `[0, n]`.
- Khi `1 <= first_day <= last_day <= n`, ta suy ra:
  - `0 <= first_day - 1 <= n - 1` (nằm trong `[0, n]`, không âm).
  - `1 <= last_day <= n` (nằm trong `[0, n]`).
- Vì vậy công thức `prefix[last_day] - prefix[first_day - 1]` không bao giờ truy cập ngoài mảng hay truy cập chỉ số âm (wrap-around).
- Khi `first_day = 1`, phần tử **`prefix[0] = 0`** được dùng, giúp công thức đúng thống nhất mà không cần nhánh `if` xử lý riêng ngày đầu tiên.

## 5. Vì sao chậm

- Dòng gây chậm trong `answer_all`: **`prefix = build_prefix(revenue)`** bị đặt **bên trong** vòng lặp `for first_day, last_day in queries:`.
- Với `n = 20.000` ngày và `q = 20.000` câu hỏi:
  - **Mã hiện tại**: dựng lại toàn bộ `prefix` `20.000` lần, mỗi lần `20.000` phép cộng → khoảng **`400.000.000` (400 triệu) phép cộng** (chưa kể `20.000` phép trừ và chi phí cấp phát mảng).
  - **Sau khi sửa** (đưa `prefix = build_prefix(revenue)` ra trước vòng lặp): chỉ dựng `prefix` **1 lần** → còn **`20.000` phép cộng** (và `20.000` phép trừ `O(1)` cho các câu hỏi), nhanh hơn hàng chục nghìn lần.

## 6. Khi dữ liệu thay đổi

- Nếu doanh thu của ngày `d` bị sửa (thay đổi một lượng `delta`) sau khi đã dựng `prefix`, mọi phần tử `prefix[k]` với `k >= d` đều trở nên lỗi thời (lệch `delta`).
- Khi đó mọi câu hỏi có khoảng ngày chứa ngày `d` (`first_day <= d <= last_day`) sẽ trả về kết quả sai lệch `delta` (chỉ các khoảng hoàn toàn trước hoặc hoàn toàn sau ngày `d` không bị đổi hiệu). Vì vậy cần dựng lại `prefix` mỗi khi dữ liệu thay đổi (hoặc dùng cấu trúc dữ liệu hỗ trợ cập nhật như Fenwick Tree / Segment Tree nếu phải sửa thường xuyên).

## 7. Độ phức tạp trước và sau khi sửa

Gọi `n = len(revenue)` và `q = len(queries)`:

- **Trước khi sửa**: thời gian **`O(q · n)`** (mỗi câu hỏi dựng lại `prefix` mất `O(n)`), bộ nhớ phụ **`O(n + q)`** (cấp phát lại mảng dài `n + 1` tới `q` lần).
- **Sau khi sửa**: thời gian **`O(n + q)`** (dựng `prefix` một lần mất `O(n)`, mỗi câu hỏi mất `O(1)`), bộ nhớ phụ **`O(n + q)`** (`prefix` dài `n + 1` và list `lines` dài `q`).

## 8. Bộ dữ liệu thử

Tất cả dùng mảng mẫu `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`:

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu: `[(1, 1)]` | `["Ngày 1 đến 1: 42 triệu đồng"]` | `["Ngày 1 đến 1: 42 triệu đồng"]` |
| Một ngày cuối: `[(10, 10)]` | `["Ngày 10 đến 10: 63 triệu đồng"]` | `["Ngày 10 đến 10: 63 triệu đồng"]` |
| Cả kỳ: `[(1, 10)]` | `["Ngày 1 đến 10: 550 triệu đồng"]` | `["Ngày 1 đến 10: 550 triệu đồng"]` |
| Hai ngày liền nhau: `[(4, 5)]` | `["Ngày 4 đến 5: 135 triệu đồng"]` (`60 + 75`) | `["Ngày 4 đến 5: 135 triệu đồng"]` |
| Danh sách câu hỏi rỗng: `[]` | `[]` | `[]` |
