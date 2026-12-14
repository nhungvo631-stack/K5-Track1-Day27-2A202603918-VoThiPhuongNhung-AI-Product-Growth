# Trạm 5 · Operating Dashboard

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân tuần 1 · hiện 49% ở đợt 3 · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân tuần 1 | W1 58% → 55% → 49% (−6 điểm lần cuối) | chưa có mốc | TỰ ĐO | G1 | XÁM |
| BÁO SỚM | L2 | AI nhóm 10% dùng nặng | Thiếu phí từng người | ≤85.000đ / >85.000 đến <99.000đ / ≥99.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O1 | AI bình quân gói trả phí | Thiếu phí gói trả tiền | ≤28.000đ / >28.000 đến 29.000đ / >29.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O2 | CAC quảng cáo | Thiếu chi và số mua từ quảng cáo | ≤420.000đ / >420.000 đến 426.000đ / >426.000đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O3 | AI mỗi tài khoản miễn phí | Có 9.000 người, thiếu phí | ≤2.500đ / >2.500 đến 6.000đ / >6.000đ | TỰ TÍNH | O2 | XÁM |
| KẾT QUẢ | G1 | Rời gói tháng | 610 cuối kỳ, thiếu nhóm đầu kỳ | ≤5,63% / >5,63% đến 16,90% / >16,90% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn quảng cáo | Thiếu O2 và O1 | ≤6 tháng / >6 đến 17,75 tháng / >17,75 tháng | TỰ TÍNH | — | XÁM |

[Khối 2](../docs/08-khoi-2-so-thang-dau.md) cho thấy W6 đợt 3 chỉ còn 13% so với 35% và 32% hai đợt trước. **Rủi ro chi phí** nếu số cuối kỳ đại diện cả tháng và đơn giá giữ như [Khối 1](../docs/02-bon-de.md), riêng gói miễn phí tốn 9.000 × 2.500đ = 22,5 triệu đồng, tương đương 36.885đ/khách trả phí, gấp hơn 6 lần phần dư 6.000đ. Đây là kịch bản, chưa có hóa đơn để tô màu.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 giảm TRONG 2 lần liên tiếp THÌ dừng tăng chi 7 ngày, tách kênh KHÔNG THÌ cấm mua lượt cài bù.
2. ⏹ NẾU L2 ≥99.000đ TRONG 2 tuần VÀ ≥100 khách trả phí mỗi tuần THÌ dừng tạo lại tự động KHÔNG THÌ cấm khóa khách dùng nhiều.
3. ⏹ NẾU O1 >29.000đ TRONG 1 tháng đã đối soát THÌ dừng triển khai mô hình đắt hơn KHÔNG THÌ cấm cắt kết luận.
4. ⏹ NẾU O2 >426.000đ TRONG 1 tháng đã chốt THÌ dừng nhóm quảng cáo đắt nhất 7 ngày KHÔNG THÌ cấm tính khách tự đến.
5. NẾU G1 >5,63% TRONG 2 tháng liền VÀ ≥200 khách đầu mỗi tháng THÌ gọi 10 khách rời gói KHÔNG THÌ cấm giảm giá đại trà.

- GUARDRAIL: Khi tăng L1, chỉ mở rộng nếu O1 nhóm thử ≤29.000đ/người/tháng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 vì W1 giảm 3 rồi 6 điểm phần trăm qua 3 đợt. Đây là tín hiệu tạm dừng tăng chi khi chưa có mốc màu. Luật 2–5 thiếu số đối soát hoặc lịch sử đủ kỳ.

## Cổng 90 ngày

Ngày 1 là 15/12/2026. Đạt thì GO. Mốc học 55% lấy từ đợt 2 trước chiến dịch, chỉ dùng cho cổng tương lai.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 nhóm thử nhắc lịch họp lần hai đã đủ 14 ngày | ≥55% | Xuất cohort W1 theo mã cuộc họp và nhóm thử | FIX luồng nhắc lịch một lần |
| Ngày 60 | O1 tháng gần nhất | ≤29.000đ | Hóa đơn AI khớp sổ thuê bao và log | PIVOT sang gói giới hạn phút |
| Ngày 90 | G2 tháng gần nhất | ≤6 tháng | Báo cáo CAC và lãi gộp theo tháng | KILL kênh quảng cáo gói hiện tại |

- KILL CRITERIA: Ngày 14/03/2027, nếu G2 > 6 tháng thì ngừng mua khách bằng quảng cáo cho gói 99.000đ.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Mốc W1 | Kiểm tra ngày 0 và mã cuộc họp, chốt 2 nhóm đủ 14 ngày | 11/01/2027 |
| L2 · Nhóm nặng | Phí theo ID trả phí trong 2 tuần | 29/12/2026 |
| O1 · AI trả phí | Ghép hóa đơn tháng với quyền gói | 05/01/2027 |
| O2 · CAC | Chi quảng cáo và lần mua đầu theo kênh | 05/01/2027 |
| O3 · AI miễn phí | Tách phí theo thời gian ở gói miễn phí | 05/01/2027 |
| G1 · Rời gói | So danh sách trả phí đầu và cuối tháng 12 | 05/01/2027 |
| G2 · Hoàn vốn | Tính O2 / (99.000đ − O1) sau đối soát | 06/01/2027 |
