# Phân tích lỗi: hai nút sắp xếp chuyến

Thứ tự mở bán (list vào): FT105, FT103, FT102, FT108, FT101, FT110.

## 1. by_price hiện tại: khóa và kết quả

Khóa hiện tại chỉ là `t[2]` (giá), không có giờ khởi hành.

| Chuyến | Giờ | Khóa `t[2]` | Vị trí trong list vào | Vị trí trong kết quả |
|---|---|---|---|---|
| FT105 | 13:00 | 290 | 1 | 4 |
| FT103 | 09:15 | 250 | 2 | 1 |
| FT102 | 07:00 | 310 | 3 | 6 |
| FT108 | 06:30 | 290 | 4 | 5 |
| FT101 | 05:30 | 250 | 5 | 2 |
| FT110 | 10:00 | 275 | 6 | 3 |

Kết quả: `FT103, FT101, FT110, FT105, FT108, FT102`.

- FT103 và FT101 có **khóa bằng nhau (250)**. `sorted`/`sort` là **ổn định**: khóa bằng nhau thì giữ nguyên thứ tự trong list vào. Trong list vào FT103 (vị trí 2) đứng trước FT101 (vị trí 5), nên FT103 vẫn đứng trước.
- Thứ tự vào ở đây là **thứ tự mở bán**, không phải thứ tự giờ. Vì vậy ổn định không giúp được gì: nó chỉ "giữ" một thứ tự sai so với tiêu chí phụ (giờ). Nhóm 290 cũng sai tương tự (FT105 13:00 đứng trước FT108 06:30). Giờ phải nằm **trong khóa** làm tiêu chí phụ.

## 2. Lỗi làm mất thứ tự mở bán

- Dòng gây lỗi: `trips.sort(key=lambda t: t[2])`. `list.sort()` xếp **tại chỗ**, sửa luôn list mà người gọi truyền vào.
- `by_price` vẫn "trả về list đã xếp" vì `return trips` trả về chính đối tượng list đó, đã được sắp xếp. Nhưng `trips` trong `__main__` và `trips` trong hàm là **cùng một đối tượng** (truyền tham chiếu). Hàm sửa list gốc nên dòng in cuối `codes(trips)` thấy list đã xếp theo giá: `FT103, FT101, FT110, FT105, FT108, FT102`, không còn thứ tự mở bán.
- Cách sửa: dùng `sorted(...)`, tạo list mới và không đụng list vào.

## 3. Nếu chỉ sửa thành `return trips.sort(key=...)`

- `list.sort()` trả về `None`, nên `by_price` trả về `None`.
- Dòng in đầu gọi `codes(None)`, tức `", ".join(t[0] for t in None)`, và báo `TypeError: 'NoneType' object is not iterable`. Chương trình dừng ngay ở dòng đầu.
- List gốc vẫn bị sửa tại chỗ, nên lỗi mất thứ tự mở bán vẫn còn.

(Đã chạy: `a.sort(key=...)` trả `None`.)

## 4. by_rating hiện tại: khóa và kết quả

Hiện tại: `sorted(trips, key=lambda t: (t[3], t[2]), reverse=True)`.

| Chuyến | Khóa (điểm, giá) |
|---|---|
| FT105 | (4.6, 290) |
| FT103 | (4.6, 250) |
| FT102 | (4.8, 310) |
| FT108 | (4.9, 290) |
| FT101 | (4.8, 250) |
| FT110 | (4.6, 275) |

- Xếp tăng theo khóa: FT103 (4.6,250), FT110 (4.6,275), FT105 (4.6,290), FT101 (4.8,250), FT102 (4.8,310), FT108 (4.9,290).
- Sau khi đảo (`reverse=True`): `FT108, FT102, FT101, FT105, FT110, FT103`.
- `reverse=True` đảo chiều **cả tuple**, nên tiêu chí phụ (giá) cũng bị giảm dần. Đề yêu cầu giá tăng dần.
- Nhóm bằng điểm bị sai:
  - nhóm 4.8: FT102 (310) đứng trước FT101 (250), đúng phải là FT101 rồi FT102;
  - nhóm 4.6: FT105 (290), FT110 (275), FT103 (250), đúng phải là FT103, FT110, FT105.
- Nhóm 4.9 chỉ có một chuyến nên không lộ lỗi. Phải nhìn vào nhóm bằng nhau ở tiêu chí chính.

## 5. Khóa đúng cho hai hàm

```python
def by_price(trips):
    return sorted(trips, key=lambda t: (t[2], t[1]))      # giá tăng, cùng giá thì giờ sớm trước

def by_rating(trips):
    return sorted(trips, key=lambda t: (-t[3], t[2]))     # điểm giảm, cùng điểm thì giá thấp trước
```

- `by_price`: giá là tiêu chí chính, giờ `"HH:MM"` là tiêu chí phụ. Chuỗi `"HH:MM"` cùng độ dài, nên so sánh chuỗi cho đúng thứ tự thời gian.
- `by_rating`: **đổi dấu** điểm (`-t[3]`), nên điểm lớn thành khóa nhỏ và đứng trước. Cột giá vẫn để nguyên và tăng dần. Cả hai cột đã đúng chiều nên không cần `reverse`. Dùng `reverse=True` sẽ đảo cả cột giá (lỗi ở mục 4).

Khóa `by_rating` sau khi đổi dấu: FT105 (-4.6,290), FT103 (-4.6,250), FT102 (-4.8,310), FT108 (-4.9,290), FT101 (-4.8,250), FT110 (-4.6,275).

Kết quả:

- by_price: `FT101, FT103, FT110, FT108, FT105, FT102`
- by_rating: `FT108, FT101, FT102, FT103, FT110, FT105`

## 6. by_rating bằng hai lượt sorted

Tính ổn định cho phép xếp **tiêu chí phụ trước, tiêu chí chính sau**:

```python
def by_rating_2pass(trips):
    step1 = sorted(trips, key=lambda t: t[2])        # lượt 1: tiêu chí phụ, giá tăng
    return sorted(step1, key=lambda t: -t[3])        # lượt 2: tiêu chí chính, điểm giảm
```

Lượt 2 giữ nguyên thứ tự giá của lượt 1 trong các nhóm cùng điểm, vì `sorted` ổn định. Đã chạy trên sáu chuyến: kết quả `FT108, FT101, FT102, FT103, FT110, FT105`, và `== sorted(trips, key=lambda t: (-t[3], t[2]))` cho `True`. Hai cách cho cùng kết quả. Cách khóa tuple gọn hơn (một lượt), còn hai lượt tốn gấp đôi thời gian nhưng vẫn là O(n log n).

## 7. Độ phức tạp

- Thời gian: `sorted` dùng Timsort, trường hợp xấu nhất và trung bình **O(n log n)**; list đã gần có thứ tự thì gần O(n). Hai lượt vẫn là O(n log n).
- Bộ nhớ phụ: `sorted` tạo list mới n phần tử, cộng bộ nhớ trộn của Timsort, nên bộ nhớ phụ là **O(n)**. Đây là cái giá của việc không sửa list vào. `list.sort()` tại chỗ cũng dùng bộ nhớ trộn phụ, tối đa O(n), nhưng không tạo bản sao.
- Tạo khóa cho mỗi phần tử: O(n) thời gian và O(n) bộ nhớ, không đổi bậc.

## 8. Bộ dữ liệu thử

Đã chạy với mã đã sửa (các bộ dữ liệu có mã chuyến FT1, FT2, FT3 cho gọn):

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa (chạy thật) |
|---|---|---|
| List rỗng `[]` | by_price `[]`, by_rating `[]` | `[]` và `[]`, list gốc không đổi |
| Một chuyến `("FT105","13:00",290,4.6)` | giữ nguyên chuyến đó | `FT105` cho cả hai nút, list gốc không đổi |
| Ba chuyến cùng giá 300: FT1 13:00 (4.0), FT2 05:30 (4.1), FT3 09:15 (4.2) | by_price theo giờ: FT2, FT3, FT1. by_rating theo điểm giảm: FT3, FT2, FT1 | by_price: `FT2, FT3, FT1`; by_rating: `FT3, FT2, FT1`; list gốc không đổi |
| Ba chuyến cùng điểm 4.5: FT1 giá 320, FT2 giá 250, FT3 giá 280 | by_price: FT2, FT3, FT1. by_rating (cùng điểm, giá thấp trước): FT2, FT3, FT1 | by_price: `FT2, FT3, FT1`; by_rating: `FT2, FT3, FT1`; list gốc không đổi |

Chạy `python sap_xep_chuyen.py` in đúng ba dòng cần hiển thị, và `pytest -q` báo `4 passed`.
