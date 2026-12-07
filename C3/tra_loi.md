# C3 - Trả lời: lý do chọn từng hàng trong bảng `cases`

Định nghĩa của chị Linh: việc sắp đến hạn là việc **chưa xong**, có hạn là **hôm nay hoặc ngày mai** theo giờ máy. Dưới đây giải thích vì sao mỗi thời điểm được chọn và nó bẫy được bản `dueSoon` sai nào.

| Hàng | Thời điểm | Mong đợi | Lý do chọn (bẫy bản sai nào) |
|---|---|---|---|
| A 09:00 07/12 | `new Date(2026, 11, 7, 9, 0)` | `T2,T4,T6` | Mốc giữa ngày có cả việc hạn hôm nay (T2) lẫn việc hạn ngày mai (T4, T6), nên bắt được bản "chỉ lấy hôm nay" (sẽ thiếu T4, T6) và bản "chỉ lấy ngày mai" (sẽ thiếu T2); đồng thời ngày 07/12 có việc đã xong T5 nằm trong cửa sổ, nên bắt luôn bản quên lọc `done` (sẽ thừa T5). |
| B 06:30 07/12 | `new Date(2026, 11, 7, 6, 30)` | `T2,T4,T6` | Mốc sáng sớm trước 07:00: bản lấy ngày theo giờ UTC (chậm 7 tiếng) sẽ lùi về 06/12 và trả ra `T1,T2`, khác hẳn kết quả đúng, nên lộ ngay bản dùng UTC thay vì giờ máy. |
| C 10:00 31/12 | `new Date(2026, 11, 31, 10, 0)` | `T7` | Mốc ngày cuối tháng: bản tính "ngày mai" bằng cách cộng 1 vào số ngày sẽ ra chuỗi `2026-12-32` thay vì `2027-01-01`, bỏ sót T7 (trả ra rỗng), nên bắt được bản vượt biên tháng/năm. |
| D 23:30 08/12 | `new Date(2026, 11, 8, 23, 30)` | `T4,T6` | Mốc tối muộn khi hôm nay là 08/12: chỉ T4, T6 (hạn hôm nay) hợp lệ, còn T2 (hạn 07/12) đã quá hạn và T7 còn xa, nên hàng này xác nhận không được lấy cả việc quá hạn lẫn việc ngoài cửa sổ hai ngày. |
