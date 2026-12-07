# C3. Bảng trường hợp cho bộ lọc sắp đến hạn

Lý do chọn từng hàng trong mảng `cases`:

- **A 09:00 07/12** (`'T2,T4,T6'`): Kiểm tra trường hợp cơ bản lúc 09:00 sáng có cả việc hạn hôm nay (T2), việc hạn ngày mai (T4, T6) và việc hạn hôm nay đã xong (T5), giúp bắt lỗi quên lọc `!t.done`, lỗi chỉ lấy hôm nay hoặc lỗi chỉ lấy ngày mai.
- **B 02:00 07/12** (`'T2,T4,T6'`): Kiểm tra thời điểm sáng sớm trước 07:00 theo giờ Việt Nam (tương ứng 19:00 ngày 06/12 theo UTC), giúp bắt lỗi lấy ngày theo giờ UTC khiến kết quả bị lệch sang T1, T2.
- **C 09:00 31/12** (`'T7'`): Kiểm tra ngày cuối tháng/cuối năm (31/12/2026 sang 01/01/2027), giúp bắt lỗi tính ngày mai bằng cách cộng thẳng `getDate() + 1` thành `'2026-12-32'` thay vì sang tháng/năm mới để khớp với T7.
- **D 09:00 09/12** (`''`): Kiểm tra trường hợp không có việc nào đến hạn trong hôm nay hoặc ngày mai (kết quả rỗng `''`), giúp đảm bảo không lấy nhầm việc quá hạn (T1) hay việc chưa có hạn (`due: null` ở T8).
