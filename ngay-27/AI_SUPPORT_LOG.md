# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Trạm 1: trả lời 3 câu và chốt loại B2C | Tôi trả lời, AI viết lại thành câu đầy đủ | Tôi đọc lại, đối chiếu với đề A ("khách cá nhân tự cài, tự trả") |
| Trạm 1: bảng đo được / chưa đo được | AI đề xuất trạng thái và phép tính từ slide 31 và Khối 1, tôi duyệt | Tôi tự bấm máy: 85.000 ÷ 99.000 ≈ 0,86; 420.000 ÷ 71.000 ≈ 5,9 tháng |
| Trạm 2: chọn 7 chỉ số (L1–L3, O1–O3, G1) | AI đề xuất danh sách từ slide 30–31, tôi duyệt | Đối chiếu luật tầng của đề: ≥ 2 báo sớm, có đèn ★, có chi phí AI, ≤ 3 kết quả. Bỏ "sau 12 tháng còn trả tiền" vì phải chờ 12 tháng mới có số |
| Trạm 2: viết thẻ đèn 8 chỉ số | AI đề xuất 3 phương án định nghĩa cho mỗi chỉ số, tôi chọn (ví dụ L1 "còn hoạt động" = có biên bản trong tuần, không phải mở app) | Tôi đọc từng thẻ, kiểm cột predicts trỏ đúng id ở tầng dưới; script kiem_nop_bai.py không còn ✗ ngoài 2 cột của Trạm 3–4 |
| Trạm 2: phản biện bằng Chat Phản biện (prompt docs/04) | AI khác soi, tôi quyết từng điểm | **Nhận:** ghi rõ tiền AI gồm chuyển giọng nói thành chữ + tóm tắt + xử lý lại (L3, O3, G1); L2 "mở" = mở trang chi tiết biên bản; O1 chỉ tính thanh toán thành công; L1 ghi kèm tỷ lệ giữ D30 tuyệt đối |
| Trạm 2: các gợi ý bị từ chối | Tôi quyết | **Từ chối:** đổi L1 thành lagging và L3 thành operating (slide 27, 31 xếp cả hai là SỚM, L1 là đèn ★); bảng 12 chỉ số (đề giới hạn 6–8); thêm tỷ lệ gia hạn (trùng O2), ARPPU (chỉ có 1 gói 99.000đ), tần suất dùng (L1 đã đo theo tuần); G2 tách theo kênh (Khối 1 chỉ có quảng cáo); thêm điều kiện "chấm điểm hữu ích" cho L2 (ít người chấm, số nhiễu); đo O3 theo đầu người (2.500đ đã có ở Khối 1, O3 cố ý bắt việc gói miễn phí phình ra) |
| Trạm 2: gợi ý để dành dùng sau | Tôi quyết | Tiền AI mỗi cuộc họp, tách huỷ chủ động / huỷ vì thanh toán lỗi: không thêm chỉ số, dùng làm bước điều tra trong luật ở Trạm 4. Lãi gộp chưa trừ phí thanh toán: ghi vào mục "chưa đo được" ở Trạm 5 |
