# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · giữ chân D60 ÷ D30 · hiện ≤ 0,65 (đợt 3) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | ★ Giữ chân D60 ÷ D30 theo đợt tuần | Đợt 3: ≤ 13 ÷ 20 = 0,65 (chưa có D60, đường chỉ đi xuống nên D60 ≤ W6); đợt 1 ≤ 0,95, đợt 2 ≤ 0,94; D30 đợt 3 chỉ 20% (đợt 1: 37%) | Xanh ≥ 0,94 · Vàng 0,83–0,94 · Đỏ < 0,83 | TỰ TÍNH | O2, G1 | ĐỎ |
| BÁO SỚM | L2 | % người mới mở biên bản trong 24 giờ | Chưa đo (Khối 2 chỉ có 34% ghi xong biên bản ngày đầu, không phải mở ra đọc) | Chưa có mốc (có mốc 28/12/2026) | TỰ ĐO | L1, O1 | XÁM |
| BÁO SỚM | L3 | Chi phí AI nhóm 10% nặng nhất ÷ 99.000đ | 85.000 ÷ 99.000 = 0,86 (số Khối 1) | Xanh ≤ 0,29 · Vàng 0,29–0,65 · Đỏ > 0,65 | TỰ TÍNH | G1 | ĐỎ |
| VẬN HÀNH | O1 | % đợt trả tiền trong 30 ngày | 610 ÷ 12.000 = 5,08% (khớp 5,1% Khối 2) | Xanh > 5% · Vàng 3%–5% · Đỏ < 3% | NGÀNH | G1 | XANH |
| VẬN HÀNH | O2 | % không gia hạn mỗi tháng | Tháng đầu, chưa ai đến kỳ gia hạn | Xanh ≤ 5,6% · Vàng 5,6%–16,9% · Đỏ > 16,9% | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O3 | Tiền AI người miễn phí ÷ doanh thu trả tiền | 9.000 × 2.500 = 22.500.000đ ÷ (610 × 99.000 = 60.390.000đ) = 37,3% | Xanh ≤ 1,0% · Vàng 1,0%–36,4% · Đỏ > 36,4% | TỰ TÍNH | G1 | ĐỎ |
| KẾT QUẢ | G1 | LTV ÷ CAC | Cần O2, chưa tính được | Xanh ≥ 3 · Vàng 1–3 · Đỏ < 1 | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn CAC (tháng) | 420.000 ÷ 71.000 = 5,9 tháng (số Khối 1; lạc quan vì chưa trừ phí thanh toán) | Xanh ≤ 6 tháng · Vàng 6–12 tháng · Đỏ > 12 tháng | TỰ TÍNH | — | XANH |

## 5 luật (⏹ = luật ngừng)

<!-- Chép gọn mỗi luật của 4-rules.md thành MỘT dòng, đủ NẾU … TRONG … (VÀ …) THÌ … KHÔNG THÌ …, giữ ⏹. -->

1. L1 ⏹ · NẾU L1 < 0,83 TRONG 2 đợt liên tiếp VÀ mỗi đợt ≥ 200 người THÌ dừng toàn bộ quảng cáo 3 tuần, hỏi 20 người rơi gần nhất, dồn cả đội sửa tuần đầu của người mới KHÔNG THÌ tăng tiền quảng cáo để bù người rơi
2. L3 · NẾU L3 > 0,65 TRONG 2 kỳ 30 ngày không chồng nhau VÀ nhóm 10% ≥ 30 người THÌ tách tiền AI theo cuộc họp, giới hạn giờ họp gói 99.000đ, mở gói dùng nhiều giá cao hơn KHÔNG THÌ tăng giá 99.000đ cho tất cả
3. O3 ⏹ · NẾU O3 > 36,4% TRONG 2 kỳ 30 ngày không chồng nhau THÌ tách tử số / mẫu số trước; nếu tiền AI miễn phí tăng thì dừng quảng cáo chỉ kéo người miễn phí và giới hạn 30 phút/cuộc họp cho người mới trước (doanh thu giảm thì chạy Luật 4) KHÔNG THÌ xoá hẳn gói miễn phí
4. O2 · NẾU O2 > 5,6% TRONG 2 tháng liên tiếp VÀ ≥ 200 người trả tiền đầu tháng THÌ tách tự huỷ / thanh toán lỗi, bật nhắc thẻ và trừ lại sau 3 ngày, hỏi lý do lúc huỷ, gọi 10 người huỷ KHÔNG THÌ giảm giá hay tặng tháng để níu khách (chỉ dư 1.000đ lãi/tháng)
5. O1 · NẾU O1 < 3% TRONG 3 đợt liên tiếp VÀ mỗi đợt ≥ 500 người THÌ hiện màn hình nâng cấp sau khi xem xong biên bản cuộc họp miễn phí thứ 3, gọi 10 người dùng hết 3 cuộc mà không mua KHÔNG THÌ hạ giá dưới 99.000đ

- GUARDRAIL: (1) Đẩy O1 lên thì O2 nhóm mới mua không vượt 5,6%; (2) siết chi phí AI theo Luật 2, 3 thì L1 không dưới 0,83 và O1 không dưới 3%, chạm thì gỡ giới hạn; (3) tăng tiền quảng cáo thì G2 đợt mới không vượt 6 tháng (CAC ≤ 426.000đ), vượt thì không tăng tiếp.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì L1 đợt 3 ≤ 0,65 đã vượt ngưỡng đỏ 0,83 với cỡ mẫu khoảng 3.000 người/đợt (≥ 200); hôm nay mới 1 đợt nên luật CHƯA chạy, nhưng số W6 của đợt 4 có trong khoảng 1 tuần tới: nếu đợt 4 cũng < 0,83 là đủ 2 đợt. Luật 3 (O3 = 37,3% đỏ) phải chờ thêm 1 kỳ 30 ngày. Lưu ý: đợt 3 là đợt sau chiến dịch quảng cáo lớn, chính là chỗ Luật 1 cần chặn.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 · % người mới mở biên bản trong 24 giờ (cổng học, 14/01/2027) | Đo xong 2 chu kỳ, mỗi chu kỳ ≥ 200 người mới có cuộc họp thật; đã hỏi 10 người không mở biên bản vì sao | File báo cáo L2 theo chu kỳ + file ghi chú 10 cuộc gọi | FIX: sửa phần ghi nhận dữ liệu hoặc kéo dài đo 2 tuần |
| Ngày 60 | O1 · % trả tiền trong 30 ngày (13/02/2027) | ≥ 3% ở 2 đợt đã đủ 30 ngày | Báo cáo "tiền đã về" từ cổng thanh toán, theo đợt | FIX một lần bằng Luật 5; đã FIX mà vẫn trượt thì PIVOT: đổi cách giới hạn gói miễn phí |
| Ngày 90 | L1 · D60 ÷ D30 (15/03/2027) | ≥ 0,83 ở 2 đợt liên tiếp, mỗi đợt ≥ 200 người | Bảng giữ chân theo đợt xuất từ dữ liệu hoạt động | PIVOT: đổi nhóm khách mục tiêu (chỉ nhắm người họp thường xuyên), không FIX lần nữa |

- KILL CRITERIA: Nếu đến 15/03/2027 O2 vẫn > 16,9% trong 2 tháng liên tiếp (khách bỏ đi trước khi hoàn vốn 420.000đ, G2 > 12 tháng) thì dừng toàn bộ chi quảng cáo và ngừng phát triển Keeply.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · % người mới mở biên bản trong 24 giờ | Ghi sự kiện "mở trang biên bản" kèm thời gian; đo 2 chu kỳ từ 15/12/2026 | 28/12/2026 |
| O2 · % không gia hạn mỗi tháng | Kỳ gia hạn đầu tiên của 610 người trả tiền; báo cáo cổng thanh toán tách tự huỷ / thanh toán lỗi | 15/01/2027 |
| G1 · LTV ÷ CAC | Cần O2 tháng đầu; LTV = 71.000 ÷ O2 | 15/01/2027 |
| L1 · D60 chính xác (hiện chỉ có mức trần) | Số tuần 8–9 của các đợt 1–3 | 28/12/2026 |
| L3 · số thật thay số Khối 1 | Log chi phí AI (chuyển giọng nói, tóm tắt, xử lý lại) theo từng người trả tiền trong 30 ngày | 15/01/2027 |
| G2 · lãi thật mỗi tháng | Trừ thêm phí cổng thanh toán, hoàn tiền, chi phí biến đổi khác khỏi 71.000đ; hiện 5,9 tháng là lạc quan | 31/12/2026 |
