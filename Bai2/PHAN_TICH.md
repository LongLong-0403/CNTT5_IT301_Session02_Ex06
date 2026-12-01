# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên

trong python phép chia `/` trả về kiểu float, kể cả khi hai toán hạng là số nguyên

-> để chia đôi và làm tròn lên 

```python
batch = (batch + 1) // 2
```

Với 625 đơn:
- Nửa lớn: (625 + 1) // 2 = 313 đơn.
- Nửa nhỏ: 625 // 2 = 312 đơn.
- Tổng: 313 + 312 = 625 đơn, không mất đơn nào.

## 2. Lỗi chia thừa
Với 1000 đơn, capacity = 500:

| batch trước | batch >= 500 | batch sau |
|---|---|---|
| 1000 | True | 500 |
| 500 | True | 250 |
| 250 | False | Dừng |

Lô đúng 500 đã đạt nhưng vẫn bị chia. Sửa điều kiện thành `batch > capacity`.

## 3. Lỗi capacity = 0

| Số lần chia | Dùng / 2 | Dùng // 2 |
|---|---|---|
| 0 | 100 | 100 |
| 1 | 50.0 | 50 |
| 2 | 25.0 | 25 |
| 3 | 12.5 | 12 |
| 7 | 0.78125 | 0 |

`batch` luôn không âm nên `batch >= 0` luôn đúng, kể cả khi về 0. Cần kiểm tra trước vòng lặp:

    if capacity <= 0:
        return None

## 4. Số lần chia với capacity = 500

| n | Số lần chia |
|---|---|
| 1.000 | 1 |
| 10.000 | 5 |
| 100.000 | 8 |
| 1.000.000 | 11 |

n tăng 10 lần thì số lần chia tăng khoảng 3–4.

## 5. Độ phức tạp
Mỗi lượt giảm batch khoảng một nửa nên thời gian là O(log n), với capacity cố định. Đổi cơ số log chỉ tạo hệ số hằng nên không cần ghi cơ số.

## 6. Với 8.000.000 đơn
8.000.000 / 500 = 16.000; 2^13 < 16.000 <= 2^14 nên cần 14 lượt.

Chạy `split_batches(8000000, 500)` được `(14, 489)`, đúng dự đoán.