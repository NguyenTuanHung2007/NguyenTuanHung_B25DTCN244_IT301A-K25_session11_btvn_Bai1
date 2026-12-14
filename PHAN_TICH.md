# Phân tích và thiết kế: màn hình bếp Jollibee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem màn hình | Không có | In từng đơn `<mã> \| <món>` và `Đang hiện <k>/6 đơn` | Khi còn chỗ sau khi làm xong đơn: in đúng số đơn hiện có |
| 2. Thêm đơn | `text`: `str` (tên món 1..40 ký tự sau `strip()`) | Cấp mã `JBxxx`, in `Đã thêm <mã>: <món>.` | Bẫy 1 (đủ 6 đơn): in thêm `<mã_cũ> rời màn hình.`. Bẫy 2 (còn chỗ): không đẩy đơn nào ra. Bẫy 4 (trống hoặc `> 40` ký tự): `Lỗi: Tên món phải có từ 1 đến 40 ký tự` |
| 3. Bếp làm xong đơn | `text`: `str` (mã đơn, không phân biệt hoa thường) | Xóa khỏi màn hình, in `Đã xong <mã>: <món>.` | Bẫy 4 (mã không có trên màn hình): `Lỗi: Đơn <MÃ> không có trên màn hình` |
| 4. Đo ba cách giữ N đơn gần nhất | Không có | Bảng `n \| del items[0] (ms) \| cắt lát (ms) \| deque (ms)` cho `N = 1.000, 2.000, 4.000` | Bẫy 3 (`m < N`): giữ đủ tất cả `m` phần tử theo đúng thứ tự |
| 5. Thoát & menu chính | `choice`: `str` (`"1"`..`"5"`) | `5`: `Bếp đóng ca. Tạm biệt!` và thoát | Bẫy 4 (nhập ngoài `1..5`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

```text
HÀM main():
    board ← make_board()
    LẶP VÔ HẠN:
        show_menu()
        choice ← input("Chọn chức năng (1-5): ").strip()
        NẾU choice == "1":      in các đơn trên board.orders và "Đang hiện {len(board.orders)}/6 đơn"
        NGƯỢC LẠI NẾU "2":      đọc tên món → gọi add_order(board, text), in đơn mới (và đơn rời nếu có) hoặc "Lỗi: ..."
        NGƯỢC LẠI NẾU "3":      đọc mã đơn → gọi finish(board, text), in "Đã xong ..." hoặc "Lỗi: ..."
        NGƯỢC LẠI NẾU "4":      gọi bench_window(SIZES) và in bảng so sánh 3 cách
        NGƯỢC LẠI NẾU "5":      in "Bếp đóng ca. Tạm biệt!" và DỪNG
        NGƯỢC LẠI:              in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Ba cách giữ N phần tử gần nhất

| Cách | Mỗi lần thêm (Big-O theo N) | m lần thêm |
|---|---|---|
| `del items[0]` | `O(N)` (khi đầy phải dời `N - 1` phần tử sang trái) | `O(m · N)` |
| cắt lát (`items[-N:]`) | `O(N)` (mỗi lần thêm tạo bản sao mới tối đa `N` phần tử) | `O(m · N)` |
| `deque(maxlen=N)` | `O(1)` (tự ghi đè/đẩy đầu trái không dịch phần tử) | `O(m)` |

Phiên bản Python, máy đo: Python 3.13.13 (Windows)

| N | del items[0] (ms) | cắt lát (ms) | deque (ms) |
|---|---|---|---|
| 1.000 | 7.7 | 32.1 | 0.5 |
| 2.000 | 11.3 | 70.8 | 0.6 |
| 4.000 | 18.7 | 118.9 | 0.5 |

Nhận xét khi `N` gấp đôi (`m = 20.000`):
- **`del items[0]`**: tăng khoảng `x1.5`–`x1.7` (`7.7 → 11.3 → 18.7 ms`) do `m - N` lần xóa đầu phải dịch mảng `N` phần tử (tốn `O(N)` mỗi lần).
- **Cắt lát (`items[-N:]`)**: tăng xấp xỉ **x2** (`32.1 → 70.8 → 118.9 ms`) vì ở **mọi** lượt trong `20.000` lần thêm đều tạo một list mới độ dài tới `N`.
- **`deque(maxlen=N)`**: gần như **không đổi** (`0.5–0.6 ms`) bất chấp `N` tăng từ `1.000` lên `4.000`, khớp với `O(1)` mỗi lần thêm.

## 4. finish và kết luận

- **Vì sao `finish` dùng `remove` trên `deque` vẫn chấp nhận được với màn hình 6 đơn?** `deque.remove()` tìm kiếm tuyến tính nên tốn `O(N)` thời gian. Tuy nhiên màn hình bếp chỉ giữ tối đa `N = 6` đơn, nên số bước tối đa là `6` — coi như hằng số `O(1)` trong thực tế, không ảnh hưởng tốc độ.
- **Nếu `N` là `100.000` thì sao?** Lúc đó mỗi lần gọi `finish` dùng `remove` có thể phải duyệt tới `100.000` phần tử (`O(N)`), gây chậm rõ rệt nếu bếp hoàn thành đơn liên tục. Khi `N` lớn, cần kết hợp thêm bảng băm (`dict`) ánh xạ `mã_đơn -> vị trí / node` hoặc dùng danh sách liên kết đôi + `dict` để vừa giữ cửa sổ vừa xóa giữa trong `O(1)`.
- **Kết luận cho Jollibee**: Hệ thống báo cáo chuỗi giữ `N` sự kiện gần nhất (hàng nghìn sự kiện) và màn hình bếp 6 đơn đều nên dùng **`deque(maxlen=N)`** vì thêm mới luôn `O(1)` và không bao giờ tốn chi phí dịch hay sao chép mảng khi `N` lớn.
