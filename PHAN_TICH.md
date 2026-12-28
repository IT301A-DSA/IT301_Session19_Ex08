# Phân tích lỗi chèn lịch lấy hàng

## 1. Chạy tay với 09:00

| Vòng | lo | hi | mid | times[mid] | ket_qua sau vòng | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 4 | 2 | 09:00 | 2 | hi = 1 |
| 2 | 0 | 1 | 0 | 08:00 | 2 | lo = 1 |

Vòng lặp dừng ở lo = hi = 1, trả 2. Vị trí đúng là 4.

## 2. Lỗi so sánh

Điều kiện `times[mid] >= t` tìm vị trí trước phần tử bằng t, theo kiểu bisect_left. Đổi thành `times[mid] > t` để tìm vị trí sau mọi phần tử bằng t.

## 3. Lỗi thứ hai

Chỉ đổi dấu so sánh, tìm 09:00 trên lịch ban đầu. Vòng 1 có lo = 0, hi = 4, mid = 2, giờ 09:00, nên lo = 3. Vòng 2 có lo = 3, hi = 4, mid = 3, giờ 09:00, nên lo = 4. Vòng lặp dừng khi lo = hi = 4, bỏ qua 10:30 và trả 5 thay vì 4. Sửa `while lo < hi` thành `while lo <= hi`.

## 4. Vì sao 07:30 vẫn đúng

Mọi giờ đều lớn hơn 07:30 nên các lần cập nhật kết quả đều hướng về đầu lịch. Mã cũ cuối cùng ghi nhận vị trí 0 dù bỏ qua một đoạn còn một phần tử.

## 5. Chạy tay bản sửa với 10:30

Lịch trước GH109 có giờ 07:30, 08:00, 08:30, 09:00, 09:00, 09:00, 10:30, 11:00.

| Vòng | lo | hi | mid | times[mid] | ket_qua sau vòng | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 7 | 3 | 09:00 | 8 | lo = 4 |
| 2 | 4 | 7 | 5 | 09:00 | 8 | lo = 6 |
| 3 | 6 | 7 | 6 | 10:30 | 8 | lo = 7 |
| 4 | 7 | 7 | 7 | 11:00 | 7 | hi = 6 |

Trả 7.

## 6. Độ phức tạp

Tìm vị trí O(log n), dựng list giờ O(n), chèn vào list O(n) do dịch phần tử. Tổng thời gian O(n), bộ nhớ phụ O(n) cho list giờ. Có thể tìm nhị phân trực tiếp trên slots và so sánh slots[mid][0] để tránh dựng list giờ.

## 7. Đổi quy định

Đổi điều kiện `times[mid] > t` thành `times[mid] >= t` để chèn trước các đơn cùng giờ, giữ điều kiện vòng lặp `lo <= hi`.

## 8. Bộ dữ liệu thử

| Dữ liệu (giờ trong lịch, giờ mới) | Mong đợi | Thực tế |
|---|---:|---:|
| [], 09:00 | 0 | 0 |
| [08:00, 09:00, 09:00, 10:30], 09:00 | 3 | 3 |
| [08:00, 09:00], 07:30 | 0 | 0 |
| [08:00, 09:00], 11:00 | 2 | 2 |
| [08:00, 09:00], 09:00 | 2 | 2 |
