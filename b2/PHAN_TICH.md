
# PHÂN TÍCH LỖI: GOM CHUYẾN THEO QUẬN

## 1. Chạy tay kịch bản (mã hiện tại)

Mã cũ sử dụng:

```python
groups = dict.fromkeys(districts, [])
```

Do tất cả các quận dùng chung một list nên mỗi chuyến thuộc quận được theo dõi đều được thêm vào cùng một list.

| Chuyến | groups sau chuyến |
|---|---|
| CX101 - Ba Đình | Ba Đình: [CX101]; Cầu Giấy: [CX101]; Hai Bà Trưng: [CX101] |
| CX102 - Cầu Giấy | Ba Đình: [CX101, CX102]; Cầu Giấy: [CX101, CX102]; Hai Bà Trưng: [CX101, CX102] |
| CX103 - Ba Đình | Ba Đình: [CX101, CX102, CX103]; Cầu Giấy: [CX101, CX102, CX103]; Hai Bà Trưng: [CX101, CX102, CX103] |
| CX104 - Long Biên | Ba Đình: [CX101, CX102, CX103]; Cầu Giấy: [CX101, CX102, CX103]; Hai Bà Trưng: [CX101, CX102, CX103]; Khác: [CX104] |
| CX105 - Cầu Giấy | Ba Đình: [CX101, CX102, CX103, CX105]; Cầu Giấy: [CX101, CX102, CX103, CX105]; Hai Bà Trưng: [CX101, CX102, CX103, CX105]; Khác: [CX104] |
| CX106 - Ba Đình | Ba Đình: [CX101, CX102, CX103, CX105, CX106]; Cầu Giấy: [CX101, CX102, CX103, CX105, CX106]; Hai Bà Trưng: [CX101, CX102, CX103, CX105, CX106]; Khác: [CX104] |
| CX107 - Gia Lâm | Ba Đình: [CX101, CX102, CX103, CX105, CX106]; Cầu Giấy: [CX101, CX102, CX103, CX105, CX106]; Hai Bà Trưng: [CX101, CX102, CX103, CX105, CX106]; Khác: [CX107] |

Trong ba quận được theo dõi chỉ có 1 đối tượng list khác nhau.

Có thể kiểm tra bằng:

```python
print(id(groups["Ba Đình"]))
print(id(groups["Cầu Giấy"]))
print(id(groups["Hai Bà Trưng"]))
```

Ba kết quả giống nhau, chứng tỏ cả ba khóa cùng tham chiếu đến một list.

## 2. Vì sao các quận dùng chung list

Lệnh:

```python
groups = dict.fromkeys(districts, [])
```

Sử dụng cùng một đối tượng list rỗng cho tất cả các khóa.

Khi thêm một chuyến vào list của một quận, các quận khác cũng thay đổi vì chúng cùng tham chiếu đến một list.

Cách sửa:

```python
groups = {district: [] for district in districts}
```

Cách này tạo một list mới cho từng quận, giúp các quận có dữ liệu độc lập.

## 3. Lỗi của khóa "Khác"

Dòng gây lỗi:

```python
groups["Khác"] = [code]
```

Mỗi khi có chuyến thuộc quận ngoài danh sách, chương trình lại tạo một list mới và ghi đè list cũ. Vì vậy chỉ còn chuyến cuối cùng.

Cách sửa bằng setdefault:

```python
groups.setdefault("Khác", []).append(code)
```

Hoặc sử dụng if:

```python
if "Khác" not in groups:
    groups["Khác"] = []
groups["Khác"].append(code)
```

Hai cách đều có độ phức tạp O(1) trung bình cho mỗi lần thêm chuyến, vì thao tác trên dict có độ phức tạp O(1) trung bình.

## 4. max(groups, key=len) so sánh gì

Lệnh:

```python
return max(groups, key=len)
```

So sánh độ dài tên các khóa trong dict, không phải số lượng chuyến của từng quận.

Với kịch bản đề bài, kết quả là Hai Bà Trưng vì tên quận này dài nhất, mặc dù không có chuyến nào.

Cách sửa là duyệt từng quận và so sánh số lượng chuyến:

```python
def busiest(groups):
    if not groups:
        return None

    busiest_district = None
    max_trips = -1

    for district, codes in groups.items():
        if len(codes) > max_trips:
            max_trips = len(codes)
            busiest_district = district

    return busiest_district
```

## 5. Quy tắc khi bằng nhau

Trong hàm busiest sử dụng điều kiện:

```python
if len(codes) > max_trips:
```

Nếu hai quận có số chuyến bằng nhau, quận xuất hiện trước sẽ được giữ lại.

Nếu đổi dấu > thành >=, quận xuất hiện sau sẽ được chọn khi hai quận bằng số chuyến.

Đặc tả cần quy định rõ trường hợp bằng nhau để kết quả luôn nhất quán và tránh điều xe dự phòng không đúng quận theo thứ tự ưu tiên.

## 6. Độ phức tạp

Gọi:
- n là số chuyến.
- k là số quận được theo dõi.

Độ phức tạp của group_by_district sau khi sửa:

- Khởi tạo dict với k quận: O(k).
- Duyệt n chuyến: O(n) trung bình.
- Kiểm tra district in groups: O(1) trung bình vì groups là dict.
- Thêm chuyến bằng append: O(1) trung bình.

Tổng độ phức tạp trung bình:

O(n + k).

Nếu kiểm tra district in districts thì phải duyệt list quận, có độ phức tạp O(k) cho mỗi chuyến.

Khi đó tổng độ phức tạp có thể tăng lên O(n × k).

Vì vậy nên kiểm tra district in groups để tận dụng khả năng tra cứu nhanh của dict.

## 7. Thứ tự khóa

Sau khi sửa, thứ tự khóa trong dict là:

1. Ba Đình
2. Cầu Giấy
3. Hai Bà Trưng
4. Khác

Các quận được thêm theo đúng thứ tự trong districts.

Khóa "Khác" chỉ được tạo khi xuất hiện chuyến ngoài danh sách theo dõi.

Trong Python, dict giữ nguyên thứ tự chèn khóa. Vì vậy "Khác" luôn đứng cuối mà không cần sắp xếp.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến, districts = [Ba Đình, Cầu Giấy] | Hai quận có list rỗng; đông nhất là Ba Đình | Đúng |
| Tất cả chuyến ở quận ngoài danh sách | Các chuyến nằm trong khóa Khác | Đúng |
| districts rỗng, có chuyến | Tất cả chuyến được gom vào Khác | Đúng |
| Hai quận có số chuyến bằng nhau | Chọn quận đứng trước | Đúng |
| Hai quận có nhiều chuyến hơn Hai Bà Trưng, dù tên Hai Bà Trưng dài nhất | Chọn quận có nhiều chuyến nhất, không chọn theo độ dài tên | Đúng |

## KẾT LUẬN

Chương trình cũ mắc ba lỗi chính:

- Sử dụng dict.fromkeys với một list chung khiến các quận cùng tham chiếu đến một danh sách.
- Ghi đè khóa Khác mỗi lần gặp chuyến ngoài danh sách nên chỉ giữ lại chuyến cuối.
- Sử dụng max(groups, key=len) khiến chương trình so sánh độ dài tên quận thay vì số lượng chuyến.

Sau khi sửa, mỗi quận có một list riêng, các chuyến ngoài danh sách được gom đầy đủ vào Khác và hàm busiest xác định đúng quận có nhiều chuyến nhất theo thứ tự ưu tiên.
