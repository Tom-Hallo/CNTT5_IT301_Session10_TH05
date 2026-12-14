# Phân tích và Thiết kế: MoMo Payment Queue CLI

## 1. Input / Output của từng chức năng & các trường hợp bẫy

### Chức năng 1: Xem hàng đợi
- **Input:** Chọn `1` từ menu chính.
- **Output (thường):** In từng yêu cầu theo dạng `<mã> | <số điện thoại> | <số tiền>` và dòng `Đang chờ: <số lượng> yêu cầu`.

### Chức năng 2: Gửi yêu cầu (`submit`)
- **Input:** Chọn `2`, nhập `Số điện thoại` và `Số tiền`.
- **Output (thường):** Sinh mã tự động `YCxxxxx` (tăng dần, không dùng lại mã cũ), thêm vào cuối hàng đợi `deque`, in `Đã nhận <mã>: <số tiền>.`.
- **Bẫy 4 (Nhập sai):**
  - Số điện thoại không đủ 10 chữ số hoặc không bắt đầu bằng `0`: In `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`.
  - Số tiền không phải số nguyên hoặc nằm ngoài `[1.000, 50.000.000]`: In `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 50.000.000`.

### Chức năng 3: Xử lý yêu cầu (`process`)
- **Input:** Chọn `3`, nhập số lượng `k` cần xử lý.
- **Output (thường):** Lấy tối đa `k` yêu cầu ở đầu hàng đợi bằng `popleft()`, in `Đã xử lý <mã>: <số tiền>` cho từng yêu cầu.
- **Bẫy 1 (Thứ tự & `k` lớn hơn số yêu cầu):** Xử lý đúng thứ tự FIFO (gửi trước xử lý trước). Nếu `k > len(queue.requests)`, chỉ xử lý hết số yêu cầu hiện có (`min(k, len(queue.requests))`).
- **Bẫy 4 (Nhập sai / hàng trống):**
  - `k` không phải số nguyên dương ($\le 0$ hoặc chữ): In `Lỗi: Số yêu cầu phải là số nguyên dương`.
  - Hàng đợi đang trống: In `Lỗi: Không có yêu cầu đang chờ`.

### Chức năng 4: Đo ba cách cài hàng đợi (`bench_drain`, `memory_report`)
- **Input:** Chọn `4`.
- **Output (thường):** In bảng thời gian (ms) lấy hết `n` phần tử (`20000`, `40000`, `80000`) bằng `list.pop(0)`, `LinkedQueue.dequeue()`, `deque.popleft()`, và dung lượng bộ nhớ (byte) của `list` vs `deque` với `80000` phần tử.
- **Bẫy 2 (Đo đúng phần cần so):** Dựng sẵn 3 hàng đợi ngoài phần tính giờ, chỉ đo vòng lặp lấy hết phần tử.
- **Bẫy 3 (Số đo theo máy):** Dùng `sys.getsizeof` đo trực tiếp trên máy chạy.

### Chức năng 5 & Menu chính sai
- **Chọn `5`:** In `MoMo cảm ơn bạn!` và thoát.
- **Chọn khác `1-5`:** In `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

---

## 2. Luồng chương trình (Mã giả)

```text
Khởi tạo queue = make_queue() (4 yêu cầu mẫu, issued = 4)
Lặp vô hạn:
    In menu chính (1-5)
    choice = đọc lựa chọn
    Nếu choice == "1":
        Duyệt queue.requests, in "<mã> | <sđt> | <tiền>"
        In "Đang chờ: <len> yêu cầu"
    Ngược lại nếu choice == "2":
        Nhập phone_text, amount_text
        Thử submit(queue, phone_text, amount_text) -> In "Đã nhận <mã>: <tiền>."
        Nếu ValueError -> In "Lỗi: " + thông báo
    Ngược lại nếu choice == "3":
        Nhập k_text
        Thử process(queue, k_text) -> In từng "Đã xử lý <mã>: <tiền>"
        Nếu ValueError -> In "Lỗi: " + thông báo
    Ngược lại nếu choice == "4":
        Chạy bench_drain((20000, 40000, 80000)) -> In bảng kết quả
        Chạy memory_report(80000) -> In số byte của list và deque
    Ngược lại nếu choice == "5":
        In "MoMo cảm ơn bạn!" và thoát
    Ngược lại:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

---

## 3. Phân tích Big-O & Bảng số đo trên máy

### Độ phức tạp (Big-O)
- `list.pop(0)`: $O(n)$ cho mỗi lần lấy (vì phải dịch chuyển $n-1$ phần tử còn lại). Lấy hết $n$ phần tử tốn $O(n^2)$.
- `LinkedQueue.dequeue()`: $O(1)$ cho mỗi lần lấy (chỉ cập nhật con trỏ `head`). Lấy hết $n$ phần tử tốn $O(n)$.
- `deque.popleft()`: $O(1)$ cho mỗi lần lấy. Lấy hết $n$ phần tử tốn $O(n)$.

### Bảng số đo thực tế trên máy (Python 3.14, Windows)

| `n` | `list.pop(0)` (ms) | `LinkedQueue` (ms) | `deque` (ms) |
| ---: | ---: | ---: | ---: |
| 20000 | 329.7 | 1.9 | 0.5 |
| 40000 | 1396.1 | 4.2 | 0.9 |
| 80000 | 5414.8 | 8.6 | 1.9 |

- **Nhận xét khi `n` tăng gấp đôi:**
  - `list.pop(0)` tăng khoảng **4 lần** ($\sim 4.2\times$ từ 20k lên 40k, $\sim 3.9\times$ từ 40k lên 80k) — đúng với độ phức tạp $O(n^2)$.
  - `LinkedQueue` tăng khoảng **2 lần** ($\sim 2.2\times$, $\sim 2.0\times$) — đúng với $O(n)$.
  - `deque` tăng khoảng **2 lần** ($\sim 2.0\times$, $\sim 2.1\times$) — đúng với $O(n)$, và nhanh hơn `LinkedQueue` khoảng **4–5 lần** do cài đặt bằng C.

---

## 4. So sánh bộ nhớ & Kết luận cho MoMo

- **Bộ nhớ (80.000 phần tử đo bằng `sys.getsizeof`):**
  - `list`: **640.056 byte**
  - `deque`: **660.760 byte** (`deque` chỉ lớn hơn `list` khoảng ~20 KB, không đáng kể).
- **So sánh `LinkedQueue` tự cài vs `collections.deque`:**
  - **Tốc độ:** `deque` được viết bằng C nên nhanh hơn hẳn `LinkedQueue` viết bằng Python thuần.
  - **Bộ nhớ:** `LinkedQueue` tạo thêm object `Node` cho mỗi phần tử (mỗi `Node` tốn thêm bộ nhớ cho object header và thuộc tính `value`, `next`), nên tổng bộ nhớ thực tế lớn hơn nhiều so với `deque` (vốn lưu mảng các block con trỏ).
  - **Công sức bảo trì:** `deque` có sẵn trong thư viện chuẩn Python, ổn định, không cần viết hay kiểm thử lại cấu trúc `Node`/con trỏ.
- **Kết luận:** Hệ thống hàng đợi thanh toán của MoMo nên sử dụng `collections.deque`.
