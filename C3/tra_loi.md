# Trả lời bài C3: Bảng trường hợp cho bộ lọc sắp đến hạn

| Tên hàng | Thời điểm | Mong đợi | Lý do chọn |
|---|---|---|---|
| `A 09:00 07/12` | `new Date(2026, 11, 7, 9, 0)` | `'T2,T4,T6'` | Mốc ban ngày chuẩn giúp kiểm tra đồng thời việc lấy cả hạn hôm nay (`T2`) lẫn ngày mai (`T4`, `T6`) và bắt lỗi quên lọc việc đã xong (`T5`), thiếu cận dưới (`T1`) hoặc chỉ lấy một ngày. |
| `B 05:00 07/12` | `new Date(2026, 11, 7, 5, 0)` | `'T2,T4,T6'` | Mốc sáng sớm trước 07:00 giờ Việt Nam (khi giờ UTC vẫn đang là tối 06/12) giúp bắt bản sai lấy ngày theo giờ UTC vì bản sai sẽ trả về `'T1,T2'`. |
| `C 09:00 31/12` | `new Date(2026, 11, 31, 9, 0)` | `'T7'` | Mốc ngày cuối tháng và cuối năm (31/12 sang 01/01) giúp bắt lỗi cộng thô `getDate() + 1` thành ngày không hợp lệ (`2026-12-32`) khiến việc `T7` (`2027-01-01`) bị bỏ sót. |
| `D 09:00 09/12` | `new Date(2026, 11, 9, 9, 0)` | `''` | Mốc ngày không có việc nào đến hạn trong hai ngày tới giúp kiểm tra trường hợp rỗng và bắt lỗi giữ nhầm việc quá hạn (`T1`, `T2`, `T4`, `T6`) hoặc việc không có hạn (`T8`, `due: null`). |
| `E 09:00 06/12` | `new Date(2026, 11, 6, 9, 0)` | `'T1,T2'` | Mốc đầu kỳ có việc đã xong ở cả hôm nay (`T3`) và ngày mai (`T5`) giúp kiểm tra chắc chắn điều kiện chưa xong được áp dụng đồng đều cho cả hai ngày. |
