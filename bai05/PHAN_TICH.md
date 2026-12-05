# Phân tích và thiết kế: lịch sử ví ZaloPay

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem số dư & chi lớn nhất) | Chọn `"1"` từ menu chính | `"Số dư: <tiền> (tính bằng <đệ quy/vòng lặp>, <n> giao dịch)"`; nếu `n <= 500` in thêm `"Khoản chi lớn nhất: <mã> <tiền>"` | Không có khoản chi nào (khi `n <= 500`): `"Chưa có khoản chi nào."`. Bằng nhau: lấy khoản đứng trước. Khi `n > 500`: tự động chuyển sang vòng lặp, không in khoản chi lớn nhất đệ quy. |
| 2 (Nạp hoặc chi) | Loại `kind_text: str`, số tiền `amount_text: str` | `"Đã ghi ZPxxx. Số dư: <tiền>"` | Loại khác NAP/CHI: `"Lỗi: Loại phải là NAP hoặc CHI"`. Tiền `<= 0`, số thực, chữ: `"Lỗi: Số tiền phải là số nguyên dương"`. Chi `>` số dư: `"Lỗi: Số dư không đủ: còn <tiền>"` (chi đúng bằng số dư vẫn hợp lệ). |
| 3 (Nạp lịch sử dài) | Chọn `"3"` từ menu chính | Nạp 6 giao dịch mẫu + 20.000 giao dịch giả lập, in `"Đã nạp lịch sử 20006 giao dịch."` | Không có dữ liệu nhập từ người dùng. |
| 4 (Đo đệ quy & vòng lặp) | Chọn `"4"` từ menu chính | Bảng thời gian (ms) với `n = 200, 400, 800` và dòng kiểm tra `5000` giao dịch (`gặp RecursionError`) | Không làm chương trình dừng khi thử `5000` giao dịch (bắt `RecursionError` bên trong `recursion_fails`). |
| 5 & Menu chính | Lựa chọn `str` | Chọn `"5"`: `"Đã đăng xuất ví. Tạm biệt!"` | Nhập khác `1..5`: `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."` |

## 2. Luồng chương trình

```text
Khởi tạo txs = make_txs()
Lặp vô hạn:
    In menu chính (1..5), đọc choice
    Nếu choice == "1": gọi balance(txs) (<= 500 dùng net_rec, > 500 dùng net_loop), nếu <= 500 gọi thêm largest_spend(txs)
    Nếu choice == "2": đọc loại và số tiền -> gọi add_tx() trong try/except ValueError -> in mã mới & số dư hoặc "Lỗi: ..."
    Nếu choice == "3": gán txs = make_txs() + make_big_txs(20000) -> in tổng số giao dịch đã nạp
    Nếu choice == "4": gọi benchmark((200, 400, 800)) và recursion_fails(5000) -> in bảng kết quả
    Nếu choice == "5": in "Đã đăng xuất ví. Tạm biệt!" -> kết thúc
    Ngược lại: báo lựa chọn không hợp lệ (1-5)
```

## 3. Call stack của net_rec

Hình call stack với 3 giao dịch (`ZP001: NAP 500.000`, `ZP002: CHI 45.000`, `ZP003: CHI 120.000`):
```text
Đẩy vào stack (đi xuống):                        Trả kết quả (rút stack đi lên):
[Khung 1] net_rec(txs, i=0) = +500000 + ...  <--  500000 + (-165000) = 335000
  [Khung 2] net_rec(txs, i=1) = -45000 + ... <--  -45000 + (-120000) = -165000
    [Khung 3] net_rec(txs, i=2) = -120000 + ... <-- -120000 + 0 = -120000
      [Khung 4] net_rec(txs, i=3) -> chạm i == len(txs), trả về 0
```

Số khung cùng lúc với n giao dịch, bộ nhớ phụ:
- Tối đa có **`n + 1` khung hàm** nằm đồng thời trên call stack (từ `i = 0` đến cơ sở `i = n`). Bộ nhớ phụ là **`O(n)`**.

`sys.getrecursionlimit()` trên máy của bạn: **`1000`**
- Vì giới hạn độ sâu đệ quy mặc định chỉ là `1000` khung (để bảo vệ ngăn xếp hệ thống), nên với `5.000` giao dịch cần tới `5.001` khung lồng nhau và bị Python chặn ngay bằng lỗi `RecursionError`.

## 4. Đệ quy và vòng lặp

Phiên bản Python, máy đo: Python 3.13, Windows 11 (CPU Intel64)

| n | Đệ quy (ms) | Vòng lặp (ms) |
|---|---|---|
| 200 | `0.028` | `0.008` |
| 400 | `0.064` | `0.015` |
| 800 | `0.131` | `0.031` |

| Tiêu chí | Đệ quy (`net_rec`) | Vòng lặp (`net_loop`) |
|---|---|---|
| Thời gian | `O(n)`, nhưng chậm hơn ~3,5–4 lần do chi phí cấp phát và thu hồi khung gọi hàm | `O(n)`, nhanh hơn rõ rệt vì chỉ tăng chỉ số và cộng biến cục bộ |
| Bộ nhớ phụ | `O(n)` (tốn `n + 1` khung trên call stack) | `O(1)` (chỉ dùng biến đơn `total`, `tx`) |
| An toàn với lịch sử dài | Không an toàn: vượt ngưỡng gây `RecursionError` | Rất an toàn: chạy mượt với 100.000+ giao dịch mà không tràn stack |

Vì sao không tăng giới hạn đệ quy (`sys.setrecursionlimit`):
1. Lịch sử giao dịch của cửa hàng tăng liên tục theo thời gian (có thể lên tới hàng trăm nghìn giao dịch), nên đặt ngưỡng cố định nào rồi cũng có lúc bị vượt qua và lãng phí `O(n)` RAM cho ngăn xếp.
2. Quan trọng hơn, nếu tăng giới hạn của Python vượt quá kích thước ngăn xếp C của hệ điều hành (trên Windows mặc định chỉ khoảng 1 MB), chương trình sẽ bị **tràn C stack và sập cứng toàn bộ tiến trình (crash)** mà `try/except` không thể bắt được.
