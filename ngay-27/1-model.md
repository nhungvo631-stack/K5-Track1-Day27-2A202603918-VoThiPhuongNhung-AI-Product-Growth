# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

## Ba câu hỏi

- Ai trả tiền: Cá nhân tự mua gói tháng 99.000đ sau khi dùng thử hoặc dùng gói miễn phí 3 cuộc họp/tháng.
- Ai dùng: Chính người cần ghi và đọc lại biên bản cuộc họp, gồm cả người chưa trả phí.
- Chạm người dùng cuối: Không có trung gian. Keeply tiếp xúc trực tiếp qua màn hình ghi họp, biên bản và nâng gói trong app.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì cá nhân tự trả tiền, tự dùng biên bản và tương tác trực tiếp với Keeply trong app.

## Bộ chỉ số của mô hình: đo được hay chưa

Bảng dựng từ [đề A](../docs/02-bon-de.md) và hướng dẫn trong repo, chưa đối chiếu được với slide LMS. Trạng thái tính tại Khối 1. Các dòng cần bổ sung dữ liệu giả định đội có thể xuất lịch sử theo mã tài khoản ẩn danh.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Lượt cài và đăng ký theo kênh | Chưa đo được, làm được trong 2 tuần | Nối lượt cài với lần tạo tài khoản đầu tiên theo kênh. |
| Kích hoạt trong 7 ngày | Chưa đo được, làm được trong 2 tuần | Ghép đăng ký với biên bản thật đầu tiên trong 7 ngày. |
| Thời gian đến giá trị đầu tiên | Chưa đo được, làm được trong 2 tuần | Lấy trung vị thời gian từ đăng ký tới khi mở biên bản thật đầu tiên. |
| L1 · Giữ chân tuần 1 | Chưa đo được, làm được trong 2 tuần | Xuất lịch sử 14 ngày của nhóm đã đủ tuổi, đếm lần họp khác ở tuần sau. |
| Giữ chân D1, D7, D30 | Chưa đo được, làm được trong 2 tuần | Truy vấn nhóm cũ đủ tuổi, đếm tạo biên bản đúng ngày tương ứng. |
| DAU, WAU, MAU và DAU/MAU | Chưa đo được, làm được trong 2 tuần | Đếm tài khoản có biên bản thật theo ngày, 7 và 30 ngày. |
| Số cuộc họp mỗi tuần | Chưa đo được, làm được trong 2 tuần | Khử trùng mã cuộc họp, chia cho số người có biên bản. |
| Tỷ lệ miễn phí sang trả phí | Chưa đo được, làm được trong 2 tuần | Ghép nhóm đăng ký cũ với lần mua đầu trong 30 ngày. |
| L2 · AI nhóm 10% dùng nặng | Đo được hôm nay | Khối 1 có mức 85.000đ, cần nhật ký tính phí theo tài khoản để dự phóng tuần. |
| O1 · AI bình quân gói trả phí | Đo được hôm nay | Khối 1 có mức 28.000đ/tháng. |
| O2 · CAC quảng cáo | Đo được hôm nay | Khối 1 có mức 420.000đ/khách mua. |
| O3 · AI mỗi tài khoản miễn phí | Đo được hôm nay | Khối 1 có mức 2.500đ/tháng. |
| G1 · Rời gói và tỷ lệ duy trì trả phí | Chưa đo được, làm được trong 2 tuần | So quyền trả phí đầu và cuối tháng đã khép, lấy 1 trừ tỷ lệ rời để ra tỷ lệ duy trì. |
| G2 · Hoàn vốn quảng cáo | Đo được hôm nay | Tính từ giá, O1 và O2 trong Khối 1. |
| MRR và ARPU | Chưa đo được, làm được trong 2 tuần | Xuất thuê bao còn hiệu lực, tính doanh thu tháng và chia cho toàn bộ tài khoản trong kỳ. |
| Lãi gộp mỗi khách mua | Đo được hôm nay | Giá trừ O1 theo Khối 1, chưa phân bổ gói miễn phí. |
| LTV và LTV/CAC thực tế | Chưa biết cách đo | Chưa có lịch sử đủ dài để biết phần đời còn lại của người đang trả phí. G1 chỉ cho mô hình ước tính. |

Chọn L1 vì một người có thể cài app rồi chỉ họp một lần. Quay lại tạo biên bản ở tuần kế tiếp là dấu hiệu sớm của nhu cầu lặp lại. Sau hai kỳ gia hạn, so G1 giữa nhóm quay lại và nhóm không quay lại trong cùng kênh mua.
