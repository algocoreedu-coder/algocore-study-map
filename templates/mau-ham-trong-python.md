# Hàm trong Python

Ôn cách gom một nhóm lệnh vào hàm, truyền dữ liệu vào và dùng kết quả trả về.

## Kiến thức

### Định nghĩa và gọi hàm

Dùng `def` để đặt tên cho một nhóm lệnh. Phần thân hàm chạy khi em gọi tên hàm kèm cặp dấu ngoặc.

```python
def say_hello():
    print("Xin chào!")

say_hello()
```

### Tham số và đối số

Trong `def greet(name):`, `name` là tham số. Khi gọi `greet("Mai")`, chuỗi `"Mai"` là đối số được truyền vào tham số đó.

### Trả về kết quả

`return` kết thúc lời gọi hàm và gửi một giá trị về nơi gọi. Em có thể gán giá trị đó cho biến và dùng tiếp.

## Ví dụ

### Tính diện tích hình chữ nhật

```python
def area(width, height):
    return width * height

result = area(4, 3)
print(result)
```

Ở lời gọi này, `width` nhận `4`, `height` nhận `3`. Giá trị `12` được gán cho `result`, sau đó `print` hiển thị nó.

## Lỗi thường gặp

### Viết tên hàm thiếu dấu ngoặc

`area` tham chiếu đến hàm. Khi cần chạy phép tính, gọi hàm bằng `area(4, 3)`.

### Nhầm print với return

`print` hiển thị dữ liệu. Nếu dòng sau cần tính tiếp bằng kết quả, hãy đưa giá trị ra ngoài hàm bằng `return`.

## Tự kiểm tra

### Đọc kết quả in ra

```python
def double(n):
    return n * 2

print(double(4) + 1)
```

Hãy dự đoán số xuất hiện trên màn hình trước khi mở đáp án.

> Chương trình in `9`. Lời gọi `double(4)` trả về `8`, sau đó biểu thức bên ngoài cộng thêm `1`.

## Bài về nhà

### Viết hàm đổi phút thành giây

Viết hàm `to_seconds(minutes)` trả về số giây tương ứng. Thử gọi hàm với `0`, `2` và `5` phút.
