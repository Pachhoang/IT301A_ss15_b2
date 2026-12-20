# Phân tích lỗi `gom_chuyen.py`

## 1. Chạy tay `group_by_district` của mã cũ

Gọi `S` là **một** list duy nhất do `dict.fromkeys(districts, [])` tạo ra: cả ba quận `Ba Đình`, `Cầu Giấy`, `Hai Bà Trưng` đều trỏ vào `S`.

| Sau chuyến | `S` (chung cho 3 quận) | Khóa `"Khác"` | Số list khác nhau |
|---|---|---|---|
| (khởi tạo) | `[]` | không có | 1 |
| CX101 (Ba Đình) | `[CX101]` | không có | 1 |
| CX102 (Cầu Giấy) | `[CX101, CX102]` | không có | 1 |
| CX103 (Ba Đình) | `[CX101, CX102, CX103]` | không có | 1 |
| CX104 (Long Biên) | không đổi | `[CX104]` (list mới) | 2 |
| CX105 (Cầu Giấy) | `[CX101, CX102, CX103, CX105]` | `[CX104]` | 2 |
| CX106 (Ba Đình) | `[CX101, CX102, CX103, CX105, CX106]` | `[CX104]` | 2 |
| CX107 (Gia Lâm) | không đổi | `[CX107]` (list mới, list `[CX104]` bị bỏ) | 2 |

Kết thúc có **2 đối tượng list khác nhau** trong `groups`: `S` dùng chung cho ba quận, và list của `"Khác"`. Kiểm chứng bằng `id(...)`: đã chạy, số `id` khác nhau của các giá trị là 1 sau khởi tạo, 2 từ chuyến CX104 trở đi, và ba quận luôn có cùng một `id`.

## 2. Vì sao `dict.fromkeys(districts, [])` dùng chung một list?

`[]` được tạo **một lần** trước khi gọi hàm, rồi `fromkeys` gán cùng đối tượng đó cho mọi khóa. `append` vào `groups["Ba Đình"]` thực chất sửa đối tượng chung, nên mọi quận đều thấy. Sửa bằng dict comprehension, mỗi lần lặp tạo một list mới:

```python
groups = {district: [] for district in districts}
```

## 3. Dòng làm `"Khác"` chỉ còn chuyến cuối

`groups["Khác"] = [code]`: mỗi lần gặp chuyến ngoài danh sách, nó **gán** một list mới thay list cũ, nên chỉ còn chuyến cuối (CX107). Phải thêm vào list cũ:

```python
groups.setdefault("Khác", []).append(code)
```

hoặc bằng `if`:

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

Hai cách **cùng độ phức tạp**: mỗi chuyến tốn O(1) trung bình (tra khóa dict rồi `append`). `setdefault` gọn hơn, tra khóa một lần; `if` tra hai lần nhưng vẫn là hằng số.

## 4. `max(groups, key=len)`

Duyệt `groups` cho ra các **khóa** (tên quận), nên `key=len` so sánh `len(tên quận)`, tức độ dài chuỗi tên, không phải số chuyến. Trong kịch bản: `len("Ba Đình")` = 7, `len("Cầu Giấy")` = 8, `len("Hai Bà Trưng")` = 12, `len("Khác")` = 4, nên ra `Hai Bà Trưng` (tên dài nhất, 0 chuyến). Viết lại bằng vòng lặp:

```python
def busiest(groups):
    best = None
    best_count = -1
    for district in groups:
        if len(groups[district]) > best_count:
            best = district
            best_count = len(groups[district])
    return best
```

`best_count` bắt đầu `-1` để quận đầu tiên (kể cả 0 chuyến) luôn được chọn; dùng `>` thì quận đứng trước không bị thay khi bằng nhau; `groups` rỗng không vào vòng lặp nên trả `None`.

## 5. Đổi `>` thành `>=`

Với `>=`, khi hai quận bằng số chuyến thì quận **đứng sau** thay quận đứng trước; kết quả đổi sang quận cuối trong các quận bằng nhau. Ví dụ `{"A": ["1"], "B": ["2"]}`: `>` chọn `A`, `>=` chọn `B`. Đặc tả cần quy tắc rõ ràng vì kết quả quyết định xe dự phòng đi đâu; không rõ thì mỗi người cài một kiểu, kết quả đổi theo cách viết (thậm chí theo thứ tự dict), không kiểm thử được và khó giải thích với trưởng ca.

## 6. Độ phức tạp sau khi sửa

n chuyến, k quận theo dõi:
- Khởi tạo k list: O(k).
- Mỗi chuyến: `district in groups` O(1) trung bình (dict băm), `append` O(1) amortized, `setdefault` O(1).
- Tổng **O(n + k)** thời gian, bộ nhớ O(n + k).

Không dùng `district in districts` vì `districts` là **list**: kiểm tra phải so từng phần tử, tốn O(k) cho mỗi chuyến, tổng O(n·k) (60 000 chuyến và hàng chục quận chậm đi hẳn). `groups` là dict nên tra O(1).

## 7. Năm bộ dữ liệu thử

Đã chạy thật, kết quả khớp.

| # | Dữ liệu | `group_by_district` | `busiest` |
|---|---|---|---|
| 1 | Không có chuyến: `trips=[]`, `districts=["A","B"]` | `{"A": [], "B": []}` (không có `"Khác"`) | `"A"` (bằng nhau 0, lấy quận đứng trước) |
| 2 | Mọi chuyến ngoài danh sách: `[("1","X"),("2","Y")]`, `["A"]` | `{"A": [], "Khác": ["1","2"]}` | `"Khác"` (2 chuyến) |
| 3 | Danh sách quận rỗng: `[("1","X")]`, `[]` | `{"Khác": ["1"]}`; với `trips=[]` cũng rỗng thì `{}` | `"Khác"`; với `{}` thì `None` |
| 4 | Hai quận bằng số chuyến: `[("1","B"),("2","A")]`, `["A","B"]` | `{"A": ["2"], "B": ["1"]}` | `"A"` (đứng trước trong dict, dù chuyến của B đặt sớm hơn) |
| 5 | Quận tên dài nhất ít chuyến nhất: `districts=["Bắc Từ Liêm","Tây Hồ"]`, 2 chuyến Tây Hồ, 1 chuyến Bắc Từ Liêm | `{"Bắc Từ Liêm": ["3"], "Tây Hồ": ["1","2"]}` | `"Tây Hồ"` (không phải tên dài nhất) |

## 8. Thứ tự khóa của dict sau khi sửa

Dict của Python giữ thứ tự thêm khóa (từ 3.7). Thứ tự là: các quận trong `districts` theo đúng thứ tự (được tạo hết trong dict comprehension **trước** vòng lặp `trips`), rồi `"Khác"` nếu có. `"Khác"` luôn cuối mà không cần sắp xếp vì nó chỉ được thêm bằng `setdefault` trong vòng lặp, tức là sau khi tất cả quận đã có mặt. Ví dụ `["Ba Đình", "Cầu Giấy", "Khác"]`. (Trường hợp riêng: nếu chính danh sách theo dõi chứa quận tên `"Khác"` thì nó đứng theo vị trí trong danh sách.)

## 9. Kết quả

`python gom_chuyen.py` in đúng 5 dòng ở mục 1 của đề; `pytest -q` → 5 passed.
