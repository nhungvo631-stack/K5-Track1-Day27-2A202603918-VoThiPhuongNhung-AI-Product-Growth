# Trạm 3 · Ngưỡng

[Khối 1 · Keeply](../docs/02-bon-de.md) là nguồn của các phép tính. Đơn vị chi phí AI là đồng/người/tháng. Dùng số chưa làm tròn để so ngưỡng. Thiếu mẫu hoặc thiếu mốc thì để XÁM. Dự phóng tuần chỉ dùng để cảnh báo, số chốt tháng mới dùng cho quyết định theo tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân tuần 1 | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 11/01/2027 | Người họp hằng tuần cần biên bản lần hai mới cho thấy thói quen, còn Khối 1 chỉ cho biết chi phí. |
| L2 | AI nhóm 10% dùng nặng | ≤85.000đ | >85.000 đến <99.000đ | ≥99.000đ | TỰ TÍNH: xem phép tính L2 | Vượt mức gốc làm mỏng phần lãi 14.000đ và chạm giá gói thì nhóm này hết đóng góp. |
| O1 | AI bình quân gói trả phí | ≤28.000đ | >28.000 đến 29.000đ | >29.000đ | TỰ TÍNH: xem phép tính O1 | Chỉ có 1.000đ dự phòng trước khi hoàn vốn vượt sáu tháng. |
| O2 | CAC quảng cáo | ≤420.000đ | >420.000 đến 426.000đ | >426.000đ | TỰ TÍNH: xem phép tính O2 | Với chi phí AI gốc, mỗi khách chỉ tạo ra 426.000đ trong sáu tháng. |
| O3 | AI mỗi tài khoản miễn phí | ≤2.500đ | >2.500 đến 6.000đ | >6.000đ | TỰ TÍNH: xem phép tính O3 | Theo kịch bản một tháng miễn phí cho mỗi khách mua, vượt 6.000đ sẽ tiêu hết phần dư sáu tháng. |
| G1 | Rời gói tháng | ≤5,63% | >5,63% đến 16,90% | >16,90% | TỰ TÍNH: xem phép tính G1 | Vàng là mất mục tiêu LTV/CAC 3 lần, đỏ là khó thu lại cả CAC. |
| G2 | Hoàn vốn quảng cáo | ≤6 tháng | >6 đến 17,75 tháng | >17,75 tháng | TỰ TÍNH: xem phép tính G2 | Sau sáu tháng đã trượt kế hoạch, sau 17,75 tháng vượt cả vòng đời khách dùng để lập kế hoạch. |

L1 lấy hai nhóm có biên bản đầu tiên ngày 15–21 và 22–28/12, chờ đủ cửa sổ quay lại đến hết 10/01/2027. Tính riêng từng nhóm rồi gộp theo số tài khoản. Chỉ áp dụng mốc mới cho kỳ sau.

## Phép tính TỰ TÍNH

### L2

- Lãi gộp nhóm nặng theo Khối 1 = 99.000 − 85.000 = 14.000đ/người/tháng.
- Nếu phí AI = 99.000đ thì lãi = 99.000 − 99.000 = 0đ. Xanh ở đây chỉ nghĩa là chi phí chưa tăng so với gốc.

### O1

- Lãi cần mỗi tháng = 420.000 / 6 = 70.000đ.
- Trần AI = 99.000 − 70.000 = 29.000đ. Dư địa so với gốc = 29.000 − 28.000 = 1.000đ.

### O2

- Lãi gộp gốc = 99.000 − 28.000 = 71.000đ/tháng.
- CAC tối đa = 6 × 71.000 = 426.000đ, cao hơn CAC gốc 420.000đ đúng 6.000đ.

### O3

- Ngân sách miễn phí còn lại mỗi khách mua = 426.000 − 420.000 = 6.000đ.
- Với giả định 1 người-tháng miễn phí/khách mua, trần = 6.000 / 1 = 6.000đ so với gốc 2.500đ.
- Ở giá gốc chỉ tài trợ được 6.000 / 2.500 = 2,4 người-tháng miễn phí/khách mua. Nếu tỷ lệ thực cao hơn, ngay cả màu xanh cũng chưa đủ để hoàn vốn toàn hệ thống.

### G1

- Giả định xác suất rời gói mỗi tháng c ổn định, lãi gộp không đổi, vòng đời kỳ vọng = 1/c tháng.
- LTV cần đạt = 3 × 420.000 = 1.260.000đ. Vòng đời cần = 1.260.000 / 71.000 ≈ 17,7465 tháng.
- Trần rời gói để đạt mục tiêu = 71.000 / 1.260.000 ≈ 5,6349% mỗi tháng.
- Điểm LTV bằng CAC = 71.000 / 420.000 ≈ 16,9048%. Làm tròn xuống hai chữ số phần trăm cho cả hai giới hạn để thận trọng.

### G2

- Hoàn vốn gốc = 420.000 / 71.000 ≈ 5,92 tháng, sát mục tiêu ≤6 tháng.
- Mốc cảnh báo cao = 1.260.000 / 71.000 ≈ 17,75 tháng theo vòng đời kế hoạch G1. Đây là giả định để phân mức rủi ro, chưa có vòng đời thực đo.

O1 và O2 lần lượt giữ yếu tố kia ở mức gốc. Khi cả hai cùng biến động, dùng G2 tính lại với số thực. G2 chưa tính O3 vì chưa biết chi phí miễn phí phân bổ cho từng khách mua.
