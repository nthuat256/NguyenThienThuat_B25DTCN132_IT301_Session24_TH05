# Phân tích và thiết kế ghép phụ kiện theo ngân sách FPT Shop

## 1. Input / Output

Các ví dụ dưới đây dùng 8 phụ kiện ban đầu. Giá và ngân sách nhập dưới dạng chuỗi, sau đó chuyển thành số nguyên đồng bằng `check_amount`.

| Chức năng | Dữ liệu nhập | Kết quả mẫu | Trường hợp đặc biệt |
|---|---|---|---|
| 1. Xem | Chọn 1 | In từ `1. FS204 \| Dán màn hình \| 90.000đ` đến `8. FS205 \| Tai nghe không dây \| 890.000đ`, kết thúc bằng `Có 8 phụ kiện` | Danh mục rỗng chỉ in `Có 0 phụ kiện`. |
| 2. Ghép đúng | Chọn 2, nhập `800000` | `800.000đ: FS201 Ốp lưng (150.000đ) + FS202 Sạc dự phòng (650.000đ), 3 bước` | `180.000đ: không có hai món nào vừa đúng, 7 bước` |
| 3. Ghép sát | Chọn 3, nhập `1.000.000` | `1.000.000đ: FS204 Dán màn hình (90.000đ) + FS205 Tai nghe không dây (890.000đ), còn dư 20.000đ` | `200.000đ: không đủ mua hai món` |
| 4. Thêm | Chọn 4, nhập `250.000`, ` fs208 `, `Bút cảm ứng` | `Đã thêm FS208 ở vị trí 4` | Nếu thêm lại, in `Lỗi: Mã phụ kiện đã có: FS208`. |
| 5. Thoát | Chọn 5 | `Danh mục có 8 phụ kiện. Tạm biệt!` | Sau khi thêm thành công một món, số lượng là 9. |

### Năm trường hợp cần kiểm tra

1. **Một món không thể dùng hai lần.** Với 180.000đ, chỉ có một món 90.000đ. Khi hai chỉ số gặp nhau, vòng lặp dừng trước khi tính 90.000 + 90.000.
2. **Hai món khác mã có thể cùng giá.** Với 500.000đ, kết quả là `500.000đ: FS207 Cáp sạc nhanh (250.000đ) + FS209 Giá đỡ điện thoại (250.000đ), 7 bước`.
3. **Giới hạn ngân sách.** Với 240.000đ, ghép sát chọn FS204 và FS201, còn dư 0đ. Với 239.999đ, không đủ mua hai món. Nếu có dưới hai món, `exact_pair` trả `(None, 0)` và `closest_pair` trả `None`.
4. **Chèn cùng giá.** FS208 giá 250.000đ nằm giữa FS207 và FS209. Hàm trả chỉ số 3, giao diện in vị trí 4. Nếu sai bất kỳ trường nào, cả danh mục và tập mã đều giữ nguyên.
5. **Danh mục lớn.** Với 300.000 giá bắt đầu từ 1.000đ và tăng 3đ mỗi dòng, ngân sách 2.000đ cho kết quả `(None, 299999)`. Bộ kiểm thử giới hạn 2 giây cho mỗi hàm ghép.

| Dữ liệu sai | Thông báo |
|---|---|
| Giá hoặc ngân sách là `abc`, `999` hoặc `50000001` | `Lỗi: Số tiền phải là số nguyên từ 1000 đến 50000000` |
| Mã `FS20` | `Lỗi: Mã phụ kiện phải có dạng FS và 3 chữ số` |
| Mã `fs201` đã tồn tại | `Lỗi: Mã phụ kiện đã có: FS201` |
| Tên rỗng sau khi bỏ khoảng trắng hai đầu hoặc dài hơn 40 ký tự | `Lỗi: Tên phụ kiện phải có từ 1 đến 40 ký tự` |
| Lựa chọn ngoài 1–5 | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Tạo danh mục bằng `make_catalog()` và tập `codes` chứa các mã hiện có.
2. In menu, đọc lựa chọn dưới dạng chuỗi.
3. Chọn 1 thì duyệt danh mục theo thứ tự tăng dần, đánh số từ 1 và in số lượng.
4. Chọn 2 hoặc 3 thì kiểm tra ngân sách rồi gọi hàm ghép tương ứng. Nếu có cặp, dùng `label` để hiển thị. Chức năng 2 in số bước kể cả khi không có cặp. Chức năng 3 tính tiền dư bằng ngân sách trừ giá hai món nếu ghép được.
5. Chọn 4 thì đọc giá, mã, tên. Kiểm tra giá, chuẩn hóa mã thành chữ hoa, kiểm tra định dạng và trùng mã, kiểm tra độ dài tên. Dùng `bisect_left` tìm vị trí, chèn món và thêm mã vào tập.
6. Chọn 5 thì in số lượng và kết thúc. Các lựa chọn khác ngoài menu được báo lỗi. Nếu gặp `ValueError`, in thông báo kèm tiền tố `Lỗi: `. Quay lại bước 2 sau mọi thao tác trừ thoát.

## 3. Thuật toán exact_pair

- **B1.** Đặt lo = 0, hi = n − 1, steps = 0.
- **B2.** Nếu lo ≥ hi, trả về (None, steps).
- **B3.** Tính tổng giá tại lo và hi. Tăng steps lên 1.
- **B4.** Nếu tổng bằng ngân sách, trả về cặp hiện tại và steps.
- **B5.** Nếu tổng nhỏ hơn ngân sách, tăng lo. Nếu tổng lớn hơn ngân sách, giảm hi. Quay lại B2.

```mermaid
flowchart TD
    A["lo = 0, hi = n − 1, steps = 0"] --> B{"lo < hi?"}
    B -->|Không| C["Trả về None và số bước"]
    B -->|Có| D["Tính tổng hai giá và tăng steps"]
    D --> E{"So với ngân sách"}
    E -->|Bằng| F["Trả về cặp và số bước"]
    E -->|Nhỏ hơn| G["Tăng lo lên 1"]
    E -->|Lớn hơn| H["Giảm hi đi 1"]
    G --> B
    H --> B
```

Các bảng dùng chỉ số từ 0. Dãy giá tính bằng đồng là 90.000, 150.000, 250.000, 250.000, 390.000, 490.000, 650.000, 890.000.

### Ngân sách 800.000đ

| Bước | lo | hi | Tổng (đ) | So sánh | Hành động |
|---|---|---|---:|---|---|
| 1 | 0 | 7 | 980.000 | Lớn hơn | hi → 6 |
| 2 | 0 | 6 | 740.000 | Nhỏ hơn | lo → 1 |
| 3 | 1 | 6 | 800.000 | Bằng | Trả FS201 và FS202 |

### Ngân sách 180.000đ

| Bước | lo | hi | Tổng (đ) | So sánh | Hành động |
|---|---|---|---:|---|---|
| 1 | 0 | 7 | 980.000 | Lớn hơn | hi → 6 |
| 2 | 0 | 6 | 740.000 | Lớn hơn | hi → 5 |
| 3 | 0 | 5 | 580.000 | Lớn hơn | hi → 4 |
| 4 | 0 | 4 | 480.000 | Lớn hơn | hi → 3 |
| 5 | 0 | 3 | 340.000 | Lớn hơn | hi → 2 |
| 6 | 0 | 2 | 340.000 | Lớn hơn | hi → 1 |
| 7 | 0 | 1 | 240.000 | Lớn hơn | hi → 0, dừng |

Kết quả là (None, 7). Hai tổng 340.000đ đến từ hai phụ kiện khác nhau cùng giá.

## 4. Vì sao bỏ được một món?

Danh mục phải xếp theo giá không giảm. Trong khoảng đang xét, lo chỉ món rẻ nhất và hi chỉ món đắt nhất.

- Khi tổng nhỏ hơn ngân sách, ghép lo với bất kỳ món nào khác trong khoảng cũng chỉ cho tổng nhỏ hơn hoặc bằng tổng vừa tính. Không cặp nào chứa lo đạt đúng ngân sách, nên tăng lo.
- Khi tổng lớn hơn ngân sách, ghép hi với bất kỳ món nào khác trong khoảng cũng cho tổng ít nhất bằng tổng vừa tính. Mọi cặp chứa hi đều vượt ngân sách, nên giảm hi.

Thứ tự mã giúp xác định vị trí chèn khi cùng giá. Lập luận loại món chỉ phụ thuộc vào thứ tự giá.

## 5. Thiết kế closest_pair

Ban đầu chưa có cặp và tổng tốt nhất bằng 0 vì mọi giá đều dương. Nếu tổng vượt ngân sách, giảm hi. Nếu tổng hợp lệ và lớn hơn kỷ lục, lưu cặp cùng tổng mới. Khi bằng kỷ lục, giữ cặp gặp trước.

Nếu vừa đúng ngân sách, dừng ngay vì không thể cải thiện. Nếu còn dư, tăng lo vì hi đã là món đắt nhất có thể ghép với lo trong khoảng hiện tại. Giảm hi lúc này chỉ làm tổng giữ nguyên hoặc nhỏ đi.

### Chạy tay với 1.000.000đ

| Bước | lo | hi | Tổng (đ) | Kỷ lục (đ) | Hành động |
|---|---|---|---:|---:|---|
| 1 | 0 | 7 | 980.000 | 980.000 | Lưu FS204 và FS205, lo → 1 |
| 2 | 1 | 7 | 1.040.000 | 980.000 | hi → 6 |
| 3 | 1 | 6 | 800.000 | 980.000 | lo → 2 |
| 4 | 2 | 6 | 900.000 | 980.000 | lo → 3 |
| 5 | 3 | 6 | 900.000 | 980.000 | lo → 4 |
| 6 | 4 | 6 | 1.040.000 | 980.000 | hi → 5 |
| 7 | 4 | 5 | 880.000 | 980.000 | lo → 5, dừng |

Cặp đầu tiên vẫn tốt nhất. Khách còn dư 1.000.000 − 980.000 = **20.000đ**.

## 6. Big-O

Gọi n là số phụ kiện. Mỗi lần chưa tìm thấy kết quả tối ưu, khoảng cách hi − lo giảm 1. Với n ≥ 2, mỗi hàm ghép tính tổng tối đa n − 1 lần.

| Thao tác | Thời gian xấu nhất | Lý do |
|---|---|---|
| Thử mọi cặp | O(n²) | Có n(n − 1)/2 cặp khác vị trí. |
| exact_pair | O(n) | Một vòng while, dừng sớm khi vừa đủ. |
| closest_pair | O(n) | Một vòng while, lưu cặp tốt nhất đã gặp. |
| add_item | O(n) | Tìm vị trí bằng bisect_left mất O(log n), chèn vào list có thể phải dịch n phần tử. |

Hai hàm ghép dùng O(1) bộ nhớ phụ. Tập mã có O(n) phần tử và cho phép kiểm tra trùng trung bình O(1). Với 300.000 món, thử hết cần 44.999.850.000 lần tính tổng, trong khi hai con trỏ cần tối đa 299.999 lần.
