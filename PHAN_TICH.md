
# Phân tích lỗi: hàm đo hiệu năng

## 1. Tính tay thời gian thật ở n = 1.000

Với 1.000 mã hàng:

- Thời gian tạo dữ liệu: `0.05 * 1000 / 1000 = 0.05 giây = 50 ms`.
- Thời gian quét danh mục: `0.002 * 1000 / 1000 = 0.002 giây = 2 ms`.
- Phần máy làm chậm: lần lượt là `4 ms, 0 ms, 1 ms, 0.5 ms, 2 ms`.

Thời gian quét thực tế của 5 lần chạy:

`6 ms, 2 ms, 3 ms, 2.5 ms, 4 ms`.

Thời gian nhanh nhất là **2 ms**.

## 2. Lỗi bấm giờ cả phần tạo dữ liệu

Code cũ đặt `make_input(n)` bên trong đoạn bấm giờ:

```python
start = clock()
data = make_input(n)
func(data)
elapsed = clock() - start
```

Điều này khiến thời gian tạo dữ liệu cũng bị tính vào thời gian chạy hàm cần đo.

Ngoài ra, dữ liệu bị tạo lại `repeat` lần, trong khi đề yêu cầu mỗi kích thước `n` chỉ tạo dữ liệu một lần.

Cách sửa:

```python
data = make_input(n)

for _ in range(repeat):
    start = clock()
    func(data)
    elapsed = clock() - start
```

## 3. Lỗi giữ sai lần chạy

Code cũ:

```python
best = 0

if elapsed > best:
    best = elapsed
```

Điều kiện `>` giữ lại thời gian lớn nhất, trong khi đề yêu cầu giữ thời gian nhỏ nhất.

Cách sửa:

```python
best = float("inf")

if elapsed < best:
    best = elapsed
```

`float("inf")` là giá trị vô cùng lớn, giúp lần chạy đầu tiên luôn được ghi nhận.

## 4. Lỗi đơn vị

Đồng hồ `clock()` trả về thời gian theo giây, nhưng bảng yêu cầu mili giây.

Cách sửa:

```python
rows.append((n, best * 1000))
```

Vì `1 giây = 1000 mili giây`.

## 5. Bảng số đo sau khi sửa

Mỗi kích thước chạy 5 lần. Hàm `measure` giữ lại thời gian nhỏ nhất.

| n | Thời gian từng lần chạy (ms) | Lần được giữ | Tỉ lệ |
|---|---|---|---|
| 1.000 | 6; 2; 3; 2.5; 4 | 2 ms (lần 2) | - |
| 2.000 | 8; 4; 5; 4.5; 6 | 4 ms (lần 2) | x2.0 |
| 4.000 | 12; 8; 9; 8.5; 10 | 8 ms (lần 2) | x2.0 |
| 8.000 | 20; 16; 17; 16.5; 18 | 16 ms (lần 2) | x2.0 |

Kết quả in ra:

```text
 1000 | 2.000 ms
 2000 | 4.000 ms | x2.0
 4000 | 8.000 ms | x2.0
 8000 | 16.000 ms | x2.0
```

## 6. Vì sao truyền đồng hồ vào hàm

Truyền `clock` vào giúp chủ động chọn đồng hồ sử dụng khi đo thời gian.

- Khi không truyền `clock`, chương trình sử dụng `time.perf_counter` để đo thời gian thực.
- Khi truyền `CLOCK.now`, chương trình sử dụng đồng hồ giả lập `SimClock`.

Nhờ đó, việc kiểm tra kết quả không phụ thuộc vào tốc độ máy tính hoặc thời gian chạy thực tế.

## 7. Bộ dữ liệu thử

| Tình huống | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `repeat = 1` | Hàm được chạy 1 lần | Đúng |
| `sizes = []` | Trả về danh sách rỗng | Đúng |
| Lần chạy đầu chậm nhất | Vẫn giữ lần chạy nhanh nhất | Đúng |
| Lần chạy cuối chậm nhất | Không giữ lần chạy cuối nếu nó chậm hơn | Đúng |
| Tạo dữ liệu mất nhiều thời gian | Không tính thời gian tạo dữ liệu | Đúng |

**Kết luận:** Hàm `measure` sau khi sửa đã tạo dữ liệu một lần cho mỗi kích thước, chỉ đo thời gian thực thi `func`, giữ lần chạy nhanh nhất và chuyển đổi kết quả sang mili giây.
