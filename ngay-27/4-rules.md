# Trạm 4 · Luật xử lý

Ưu tiên bảo vệ ngân sách khi chưa rõ người mới có quay lại. L1 chưa có mốc tuyệt đối. Luật 1 dùng chiều biến động giữa các đợt để tạm dừng tăng chi trong lúc kiểm tra dữ liệu. Quy tắc xu hướng này được bổ sung sau khi đọc Khối 2, không dùng để đổi màu L1.

## Luật 1 · L1 ⏹

- NẾU: L1 giảm so với đợt liền trước (chênh lệch < 0 điểm phần trăm).
- TRONG: 2 lần so sánh liên tiếp giữa 3 đợt đã có số W1.
- THÌ: Dừng tăng ngân sách quảng cáo 7 ngày. Growth tách W1 theo kênh và kiểm tra mẫu số từng đợt, PM mời 5 người chỉ ghi một lần để tìm lý do bỏ cuộc.
- KHÔNG THÌ: Không mua thêm lượt cài để bù số người không quay lại.

Dùng W1 công bố để sàng lọc. Nếu các đợt khác cách tính hoặc lệch lịch nghỉ, tính lại trên cùng cửa sổ và cùng kênh trước khi cắt chiến dịch. Không kết luận quảng cáo gây giảm giữ chân chỉ từ ba đợt.

## Luật 2 · L2 ⏹

- NẾU: L2 ≥ 99.000đ/người/tháng theo dự phóng.
- TRONG: 2 tuần trọn vẹn liên tiếp, mỗi tuần tính riêng.
- VÀ: Mỗi tuần có ít nhất 100 người trả phí để nhóm đầu có ít nhất 10 người.
- THÌ: Dừng tự động tạo lại biên bản khi đầu vào không đổi, kỹ sư kiểm tra 10 cuộc họp tốn phí nhất bằng mã sự kiện.
- KHÔNG THÌ: Không khóa tài khoản khách họp nhiều để kéo số bình quân xuống.

## Luật 3 · O1 ⏹

- NẾU: O1 > 29.000đ/người/tháng.
- TRONG: 1 tháng đã đối soát đủ hóa đơn với nhật ký tác vụ.
- THÌ: Dừng triển khai mô hình đắt hơn, chạy đối chiếu bản hiện tại và bản tiết kiệm trên 20 cuộc họp thử có đáp án.
- KHÔNG THÌ: Không cắt phần kết luận cuộc họp để giảm số từ đầu ra.

## Luật 4 · O2 ⏹

- NẾU: O2 > 426.000đ/khách mua mới.
- TRONG: 1 tháng đã chốt chi quảng cáo và loại giao dịch hoàn tiền.
- THÌ: Tạm dừng nhóm quảng cáo có CAC cao nhất trong 7 ngày, Growth kiểm tra đường đi từ lần nhấp đến lần mua.
- KHÔNG THÌ: Không cộng khách tự tìm đến vào mẫu số để làm rẻ CAC.

## Luật 5 · G1

- NẾU: G1 > 5,63% mỗi tháng.
- TRONG: 2 tháng liên tiếp.
- VÀ: Mỗi đầu tháng có ít nhất 200 người trả phí để một người rời gói chỉ làm thay đổi tối đa 0,5 điểm phần trăm.
- THÌ: Gọi 10 khách vừa mất gói, tách lỗi thanh toán khỏi lý do bỏ dùng và sửa lỗi phổ biến nhất trong tuần.
- KHÔNG THÌ: Không giảm đồng loạt giá 99.000đ để níu cả người không còn nhu cầu.

## Guardrail

- Khi thử tăng L1, O1 của nhóm thử nghiệm phải ≤ 29.000đ/người/tháng. Vượt trần thì dừng mở rộng thử nghiệm dù L1 tăng. Nếu chưa đo được O1, giữ nguyên quy mô thử.
