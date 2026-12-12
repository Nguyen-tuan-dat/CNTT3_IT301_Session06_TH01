# PHAN_TICH.md

# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem quầy | Không có | In từng thuốc theo thứ tự; in `Đang lưu <size>/<capacity> ô, đã chép <copies> lần` | Chỉ in `size` thuốc; không in các ô `None` còn trống |
| 2. Nhập thuốc | Mã (chuỗi), tên (chuỗi), số hộp (chuỗi chuyển thành số nguyên) | Mã mới: thêm cuối và báo `Đã thêm mới <mã>: còn <n> hộp.` Mã cũ: cộng dồn, bỏ qua tên và báo `Đã cộng thêm <mã>: còn <n> hộp.` | Mã sai: `Mã thuốc phải có dạng LC và 3 chữ số`; số hộp không phải số nguyên dương: `Số hộp phải là số nguyên dương`; tên mới rỗng: `Tên thuốc không được để trống`. Không thay đổi quầy khi dữ liệu không hợp lệ |
| 3. Tra cứu | Mã thuốc (chuỗi) | Có: `Vị trí <i>: <tên>, còn <n> hộp (so sánh <k> mã).` | Không có: `Không có thuốc này (so sánh <k> mã).` |
| 4. Bán thuốc | Mã (chuỗi), số hộp cần bán (chuỗi chuyển thành số nguyên) | Trừ số hộp và trả về thuốc sau khi bán | Mã không có: `Không có thuốc <MÃ>`; số hộp không hợp lệ: `Số hộp phải là số nguyên dương`; bán quá tồn: `Không đủ hàng: còn <n> hộp`. Quầy giữ nguyên nếu lỗi |
| 5. Thoát | Không có | In `Đã đóng quầy. Chúc sức khỏe!` và kết thúc vòng lặp | Không có |
| Menu sai | Lựa chọn (chuỗi) | — | In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hiện lại menu |

## 2. Luồng chương trình

1. Tạo quầy bằng `make_shelf()`; quầy có ba thuốc mẫu.
2. Hiện menu và nhận lựa chọn.
3. Nếu chọn 1, duyệt các phần tử từ chỉ số `0` đến `size - 1`, in thuốc và thông tin mảng.
4. Nếu chọn 2, nhận mã, tên, số hộp; kiểm tra mã và số hộp. Tìm mã:
   - Nếu đã có, cộng số hộp vào thuốc cũ, không cần tên mới.
   - Nếu chưa có, kiểm tra tên không rỗng rồi thêm thuốc vào cuối.
   - Nếu có lỗi, in `Lỗi: <thông báo>` và tiếp tục vòng lặp.
5. Nếu chọn 3, đặt `checks = 0`, tìm mã tuyến tính và in vị trí/tên/số hộp cùng số lần so sánh.
6. Nếu chọn 4, kiểm tra số hộp, tìm thuốc, kiểm tra tồn kho; chỉ trừ số hộp khi mọi điều kiện hợp lệ.
7. Nếu chọn 5, in lời chào kết thúc và thoát vòng lặp. Lựa chọn khác thì báo menu không hợp lệ.

## 3. Mảng động khi thêm 1 đến 9 thuốc

Capacity ban đầu là 1. Khi `size == capacity`, tạo vùng mới có capacity gấp đôi và chép toàn bộ phần tử đang dùng sang. `copies` là tổng số phần tử được chép trong các lần đổi vùng.

| Lần thêm | size sau thêm | capacity sau thêm | copies phát sinh ở lần này | copies tích lũy |
|---:|---:|---:|---:|---:|
| 1 | 1 | 1 | 0 | 0 |
| 2 | 2 | 2 | 1 | 1 |
| 3 | 3 | 4 | 2 | 3 |
| 4 | 4 | 4 | 0 | 3 |
| 5 | 5 | 8 | 4 | 7 |
| 6 | 6 | 8 | 0 | 7 |
| 7 | 7 | 8 | 0 | 7 |
| 8 | 8 | 8 | 0 | 7 |
| 9 | 9 | 16 | 8 | 15 |

Tổng số lần chép khi thêm `n` thuốc là:

`1 + 2 + 4 + ... + 2^k`, với các số hạng là những capacity cũ tại các lần phải mở rộng và `2^k < n` (tương đương tổng hình học, nhỏ hơn `2n`). Vì vậy tổng số phần tử phải chép là `O(n)`. Một lần `append` riêng lẻ đôi khi phải chép nhiều phần tử, nhưng phần lớn lần thêm không cần đổi vùng. Tính trung bình trên nhiều lần thêm, chi phí mỗi lần là `O(1)` (amortized).

## 4. Tìm theo mã và Big-O

Với quầy mẫu có 3 thuốc:

| Trường hợp tìm | Số lần so sánh |
|---|---:|
| Mã ở đầu (`LC101`) | 1 |
| Mã ở cuối (`LC103`) | 3 |
| Mã không có (`LC999`) | 3 |

| Thao tác | Big-O | Lý do |
|---|---|---|
| `append` không đổi vùng | `O(1)` | Gán phần tử vào ô trống kế tiếp và tăng `size` |
| `append` có đổi vùng | `O(n)` | Phải tạo vùng mới và chép `n` phần tử đang có |
| `append` trung bình (amortized) | `O(1)` | Mở rộng gấp đôi nên tổng số lần chép qua `n` lần thêm là `O(n)` |
| `find` | `O(n)` | Tìm tuyến tính, trường hợp xấu nhất phải so sánh toàn bộ `n` mã |
| `items` | `O(n)` | Tạo danh sách mới gồm đúng `size` phần tử |

