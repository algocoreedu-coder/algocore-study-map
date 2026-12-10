# Vòng lặp for

Lặp một thao tác nhiều lần và đọc được kết quả của từng lượt lặp.

## Kiến thức

### Khi nào dùng for?

Dùng `for` khi muốn thực hiện một thao tác cho từng phần tử của một dãy. Mỗi lượt, biến lặp nhận một giá trị mới rồi Python chạy khối lệnh thụt vào bên dưới.

```python
for fruit in ["táo", "cam", "xoài"]:
    print(fruit)
```

Chương trình in mỗi loại trái cây trên một dòng.

### Cách dùng range()

`range(5)` tạo các giá trị từ `0` đến `4`. `range(1, 6)` bắt đầu từ `1` và dừng trước `6`.

- `start` là giá trị bắt đầu.
- `stop` là mốc dừng, được loại khỏi dãy.
- `step` là bước nhảy, mặc định bằng `1`.

### Truy vết biến lặp

Với `for i in range(1, 4)`, ghi giá trị của `i` qua mỗi lượt: `1 → 2 → 3`. Sau mỗi lượt, ghi thêm output hoặc giá trị của biến đang thay đổi.

## Ví dụ đã học

### In số từ 1 đến 5

```python
for number in range(1, 6):
    print(number)
```

Kết quả gồm 5 dòng, lần lượt từ `1` đến `5`. Mốc `6` đánh dấu nơi dừng.

### Cộng các số

```python
total = 0
for number in range(1, 4):
    total += number
print(total)
```

Sau mỗi lượt, `total` lần lượt là `1`, `3` và `6`. Lệnh `print` ở ngoài vòng lặp nên kết quả chỉ xuất hiện một lần.

## Lỗi thường gặp

### Thiếu giá trị cuối

`range(1, 5)` cho dãy `1, 2, 3, 4`. Để gồm cả `5`, dùng `range(1, 6)`.

### Sai thụt dòng

Dòng thụt vào sau `for` chạy ở mỗi lượt. Dòng trở về lề cũ chạy sau khi vòng lặp kết thúc.

## Tự kiểm tra

### Dự đoán kết quả

Đoạn code sau in ra những giá trị nào? Thử ghi kết quả trước khi mở đáp án.

```python
for i in range(2, 9, 3):
    print(i)
```

> Chương trình in `2`, `5`, `8`, mỗi giá trị trên một dòng. Lượt tiếp theo sẽ là `11` nên Python dừng.

### Sửa dòng code

Đổi `range(1, 10)` để chương trình in đủ các số từ `1` đến `10`.

> Đổi thành `range(1, 11)` vì giá trị `stop` được loại khỏi dãy.

## Bài về nhà

### In các số chẵn

Viết một vòng lặp in các số chẵn từ `2` đến `20`, mỗi số trên một dòng. Tự kiểm tra chương trình in đủ `10` dòng.

### Tính tổng từ 1 đến 10

Dùng một biến `total` để tính tổng các số từ `1` đến `10`. Dự đoán đáp số, chạy chương trình rồi đối chiếu.
