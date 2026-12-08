# Phân tích và thiết kế: giá cổ phiếu SSI

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Thêm giá | Giá: str | Đã thêm phiên mới | Giá phải là số nguyên từ 1.000 đến 10.000.000 |
| Xem k phiên | k: int | Danh sách giá và giá trung bình | Số phiên phải là số nguyên dương |
| Tìm mức lãi tốt nhất | prices: list | Phiên mua, phiên bán và tiền lãi | Không có cách mua bán nào có lãi |
| Đo hiệu năng | sizes: tuple | Bảng thời gian và bộ nhớ | Không có |
| Thoát | Chọn 5 | Thông báo tạm biệt | Không có |

- Nếu k lớn hơn số phiên thì lấy tất cả
- Nếu danh sách rỗng hoặc chỉ có một phiên thì không có lãi
- Nếu cùng mức lãi thì chọn phiên bán sớm nhất, sau đó chọn phiên mua sớm nhất
- Nếu nhập sai menu thì báo lỗi và cho nhập lại

## 2. Luồng chương trình

- Khởi tạo danh sách 10 phiên mẫu
- Hiển thị menu cho người dùng lựa chọn
- Chọn 1: nhập và thêm giá phiên mới
- Chọn 2: nhập k, lấy k phiên gần nhất và tính trung bình
- Chọn 3: tìm phiên mua và bán có lãi cao nhất
- Chọn 4: đo thời gian và bộ nhớ
- Chọn 5: thoát chương trình
- Nếu nhập sai thì báo lỗi và quay lại menu

## 3. Thử mọi cặp và một lượt duyệt

| Cách | Số phép so sánh | Big-O | Ước tính 500.000 phiên |
|---|---|---|---|
| Thử mọi cặp | n(n-1)/2 cặp | O(n^2) | 124.999.750.000 cặp, khoảng 1 giờ 3 phút |
| Một lượt | 2(n-1) phép so sánh | O(n) | 999.998 phép so sánh, khoảng 15,18 ms |

Thời gian của cách một lượt được ước tính từ kết quả đo 200.000 phiên:
6,07 x 500.000 / 200.000 = 15,18 ms
Thời gian thử mọi cặp chỉ là ước tính nếu mỗi cặp mất thời gian tương đương một lượt lặp của best_trade, không phải số đo thực tế
- Cách thử mọi cặp dùng hai vòng lặp nên khi n tăng thì thời gian tăng nhanh
- Cách một lượt chỉ cần lưu giá thấp nhất và mức lãi lớn nhất
- Bộ nhớ phụ của best_trade là O(1)

Chạy tay trên 10 phiên mẫu:

| Phiên | Giá | Phiên thấp nhất đến đây | Lãi tốt nhất |
|---|---|---|---|
| 1 | 97500 | 1 | 0 |
| 2 | 98200 | 1 | 700 |
| 3 | 96800 | 3 | 700 |
| 4 | 95400 | 4 | 700 |
| 5 | 99100 | 4 | 3700 |
| 6 | 101300 | 4 | 5900 |
| 7 | 100200 | 4 | 5900 |
| 8 | 102800 | 4 | 7400 |
| 9 | 101900 | 4 | 7400 |
| 10 | 103500 | 4 | 8100 |

Kết quả: mua phiên 4, bán phiên 10
Tiền lãi: 103500 - 95400 = 8100 đồng

## 4. Số đo trên máy của bạn

Phiên bản Python: 3.13.13
Máy đo: MacBook Air M5 (Apple Silicon)

| n | best_trade (ms) | getsizeof (byte) |
|---|---|---|
| 50.000 | 2.91 | 444376 |
| 100.000 | 3.86 | 800984 |
| 200.000 | 6.07 | 1624056 |

Nhận xét:
- Từ 50.000 lên 100.000 phiên, thời gian tăng 1,33 lần, bộ nhớ tăng 1,80 lần
- Từ 100.000 lên 200.000 phiên, thời gian tăng 1,57 lần, bộ nhớ tăng 2,03 lần
- Thời gian và bộ nhớ có xu hướng tăng tuyến tính theo n
- Thời gian đo không tăng đúng 2 lần vì còn phụ thuộc vào điều kiện chạy trên máy
- getsizeof chỉ tính bộ nhớ của list và các ô chứa tham chiếu, không tính bộ nhớ của các số nguyên bên trong
