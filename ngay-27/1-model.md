# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Khách cá nhân tự bấm mua gói tháng 99.000đ trong app, không có công ty nào trả thay.
- Ai dùng: Chính người đã trả tiền, dùng Keeply để ghi biên bản các cuộc họp của mình. Người trả tiền và người dùng là một.
- Chạm người dùng cuối: Không có trung gian. Khách tự cài app, tự đăng ký và tự thanh toán, nên Keeply chạm trực tiếp người dùng qua chính app và có dữ liệu sử dụng của họ.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ chính người dùng cá nhân (gói 99.000đ/tháng), người trả tiền cũng là người dùng, và không có bên trung gian nào đứng giữa Keeply và khách.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Sau 30 ngày, tỷ lệ người ở lại đã ngừng rơi chưa | Chưa đo được, làm được trong 2 tuần | Bảng sự kiện của app đã ghi ai mở app ngày nào. Cần dựng bảng theo đợt (người đăng ký cùng tuần) để xem % còn dùng ở D7, D30, D60 |
| % người mới làm được một việc có ích ngay ngày đầu | Chưa đo được, làm được trong 2 tuần | Phải chốt "việc có ích" là gì (ví dụ: nhận được biên bản hoàn chỉnh của cuộc họp đầu tiên), rồi gắn sự kiện đó vào app |
| Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | Đo được hôm nay | Khối 1: 85.000đ ÷ 99.000đ ≈ 0,86. Hằng tháng lấy từ hoá đơn nhà cung cấp mô hình AI, ghép theo từng người dùng |
| % người dùng thử chuyển sang trả tiền | Đo được hôm nay | Bảng người dùng của app (số người dùng gói miễn phí) và cổng thanh toán (số người mua gói). Keeply không có dùng thử có hạn, nên "dùng thử" ở đây là gói miễn phí 3 cuộc họp/tháng |
| Sau 12 tháng còn bao nhiêu người trả tiền | Chưa biết cách đo | Phải chờ một đợt khách đủ 12 tháng mới có số thật. Trước đó chỉ ước được từ tỷ lệ huỷ hằng tháng, và đó là suy đoán chứ không phải số đo |
| Thời gian hoàn vốn CAC | Đo được hôm nay | Khối 1: CAC 420.000đ ÷ (99.000đ − 28.000đ) = 420.000 ÷ 71.000 ≈ 5,9 tháng |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | CAC đã có ở Khối 1. LTV cần biết khách ở lại bao lâu, tức là cần tỷ lệ huỷ hằng tháng lấy từ cổng thanh toán |
