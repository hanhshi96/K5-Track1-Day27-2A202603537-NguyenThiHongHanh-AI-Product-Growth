# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân sau D30 đã ngừng rơi chưa (D60 ÷ D30) | ≥ 0,94 | 0,83–0,94 | < 0,83 | TỰ TÍNH: xem phép tính L1 | Mất thêm người từ D30 tới D60 tương đương tỷ lệ huỷ một tháng, nên đèn L1 lấy đúng hai mốc của O2 (1 − 5,6% và 1 − 16,9%) để báo trước O2 |
| L2 | Người mới thấy giá trị ngay ngày đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 28/12/2026 | Không có số ngành cho chỉ số này (slide 31 ghi phải tự đo) và Khối 1 không có căn cứ để tính, nên đo 2 tuần rồi lấy làm mốc thay vì đoán; mỗi lần báo cáo ghi kèm số người của đợt, đợt quá ít người thì chưa tô màu |
| L3 | Tiền AI của nhóm dùng nặng ÷ doanh thu mỗi người | ≤ 0,29 | 0,29–0,65 | > 0,65 | TỰ TÍNH: xem phép tính L3 | 0,29 là mức tiền AI cao nhất để một người dùng nặng vẫn hoàn vốn CAC trong 6 tháng; trên 0,65 thì họ cần hơn 12 tháng mới hoàn vốn |
| O1 | Người dùng miễn phí chuyển sang trả tiền | > 5% | 3%–5% | < 3% | NGÀNH: Menlo Ventures (06/2025, cả thị trường AI cho người dùng cá nhân ≈ 3% trả tiền) và ước tính ChatGPT 2025 (~5%), deck Day 27 slide 33 · kiểm tra 14/12/2026 | Cả hai là mô hình miễn phí → trả tiền như Keeply (không dùng RevenueCat 8,5% vì số đó đo người đã bắt đầu dùng thử, nhóm có ý định mua cao hơn); dưới mức trung bình thị trường 3% là đỏ. Giới hạn: slide 33 đo % người trả tiền trên tổng người dùng, không phải theo đợt 30 ngày |
| O3 | Tiền AI cho người dùng miễn phí ÷ doanh thu | ≤ 1,0% | 1,0%–36,4% | > 36,4% | TỰ TÍNH: xem phép tính O3 | Tiền AI cho người miễn phí được trả bằng lãi gộp của người trả tiền; mục tiêu hoàn vốn 6 tháng chỉ chừa 1.000đ mỗi người, còn quá 36.000đ thì hoàn vốn vượt 12 tháng |
| O2 | Tỷ lệ huỷ gói mỗi tháng | ≤ 5,6% | 5,6%–16,9% | > 16,9% | TỰ TÍNH: xem phép tính O2 | 5,6% là mức huỷ cao nhất còn giữ được LTV/CAC ≥ 3; trên 16,9% thì khách trung bình bỏ đi trước khi trả hết CAC |
| G1 | LTV/CAC | ≥ 3 | 1–3 | < 1 | TỰ TÍNH: xem phép tính G1 | 3 là mục tiêu công ty trong Khối 1; dưới 1 nghĩa là mỗi khách mang lại ít lãi gộp hơn tiền quảng cáo bỏ ra để có họ |
| G2 | Thời gian hoàn vốn CAC | ≤ 6 tháng | 6–12 tháng | > 12 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu công ty trong Khối 1; 12 tháng là mức đèn của bộ chỉ số B2C trong deck Day 27 (slide 31) |

## Phép tính TỰ TÍNH

Mỗi ngưỡng TỰ TÍNH một mục `### <id>`. Suy ngược từ Khối 1 của bài bạn chọn (bài D: file Day 24), ghi từng bước có số, có phép toán, có dấu `=` hoặc `≈`. Tự bấm máy tính lại mọi phép tính AI đưa ra.

### O2

Câu hỏi: muốn LTV/CAC ≥ 3 thì tỷ lệ huỷ mỗi tháng tối đa là bao nhiêu?

- Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ (Khối 1)
- LTV cần đạt = 3 × 420.000 = 1.260.000đ
- Số tháng khách phải ở lại = 1.260.000 ÷ 71.000 ≈ 17,75 tháng
- Huỷ tối đa mỗi tháng = 1 ÷ 17,75 ≈ 5,6% → **Xanh ≤ 5,6%**
- Mốc đỏ (LTV < CAC): số tháng tối thiểu = 420.000 ÷ 71.000 ≈ 5,92 tháng
- Huỷ mỗi tháng = 1 ÷ 5,92 ≈ 16,9% → **Đỏ > 16,9%**

Giới hạn: 28.000đ chỉ là tiền AI; chưa trừ phí thanh toán và tiền AI cho người dùng miễn phí, nên LTV thật thấp hơn và mức 5,6% còn hơi lỏng.

### L1

Câu hỏi: tỷ lệ D60 ÷ D30 bao nhiêu thì tương đương mức huỷ của O2?

- D60 ÷ D30 = phần người còn lại sau 30 ngày kể từ D30 = 1 − tỷ lệ rơi trong 30 ngày đó
- Xanh: 1 − 5,6% ≈ 0,94 → **Xanh ≥ 0,94**
- Đỏ: 1 − 16,9% ≈ 0,83 → **Đỏ < 0,83**

Giới hạn: L1 đếm mọi người dùng (cả gói miễn phí) và "còn hoạt động" chứ không phải "còn trả tiền", nên đây là suy gần đúng. Sau 2 đợt đo thật sẽ so lại với O2 để chỉnh.

### G1

- Xanh ≥ 3: mục tiêu công ty trong Khối 1.
- Đỏ < 1: LTV < CAC, tức LTV < 420.000đ. Với lãi gộp 71.000đ/tháng, khách ở lại dưới 420.000 ÷ 71.000 ≈ 5,92 tháng là đỏ (cùng mốc với đỏ của O2).
- Hiện chưa tính được G1 vì chưa có tỷ lệ huỷ thật (O2).

### G2

- Hoàn vốn hiện tại = CAC ÷ lãi gộp mỗi tháng = 420.000 ÷ 71.000 ≈ 5,9 tháng (Khối 1)
- Xanh ≤ 6 tháng: mục tiêu công ty trong Khối 1. Mức 5,9 tháng chỉ dư khoảng 0,1 tháng: lãi gộp mỗi người giảm hơn 1.000đ (420.000 ÷ 6 = 70.000đ) là sang vàng.
- Đỏ > 12 tháng: mức đèn của bộ chỉ số B2C trong deck Day 27 (slide 31). Tương đương lãi gộp mỗi người dưới 420.000 ÷ 12 = 35.000đ/tháng.

### L3

Câu hỏi: người dùng nặng tốn tối đa bao nhiêu tiền AI để chính họ vẫn hoàn vốn CAC đúng mục tiêu?

- Hoàn vốn ≤ 6 tháng → lãi gộp cần ≥ 420.000 ÷ 6 = 70.000đ/tháng
- Tiền AI tối đa = 99.000 − 70.000 = 29.000đ → 29.000 ÷ 99.000 ≈ 0,29 → **Xanh ≤ 0,29**
- Hoàn vốn > 12 tháng → lãi gộp < 420.000 ÷ 12 = 35.000đ/tháng
- Tiền AI = 99.000 − 35.000 = 64.000đ → 64.000 ÷ 99.000 ≈ 0,65 → **Đỏ > 0,65**
- Hiện tại (Khối 1): 85.000 ÷ 99.000 ≈ 0,86 → đỏ. Lãi gộp của một người dùng nặng = 99.000 − 85.000 = 14.000đ, cần 420.000 ÷ 14.000 = 30 tháng mới hoàn vốn.

### O3

Câu hỏi: tiền AI cho người dùng miễn phí được trả bằng lãi gộp của người trả tiền, vậy được phép chiếm tối đa bao nhiêu % doanh thu?

- O3 × 99.000 = tiền AI cho người miễn phí mà mỗi người trả tiền đang gánh
- Hoàn vốn ≤ 6 tháng cần lãi gộp 70.000đ; đang có 71.000đ → chỉ dư 71.000 − 70.000 = 1.000đ
- 1.000 ÷ 99.000 ≈ 1,0% → **Xanh ≤ 1,0%**
- Hoàn vốn > 12 tháng khi lãi gộp < 35.000đ → dư 71.000 − 35.000 = 36.000đ
- 36.000 ÷ 99.000 ≈ 36,4% → **Đỏ > 36,4%**

Ý nghĩa: mục tiêu hoàn vốn 6 tháng gần như không chừa chỗ cho gói miễn phí. Ví dụ minh hoạ (không phải số thật): 20 người miễn phí cho mỗi người trả tiền → 20 × 2.500 = 50.000đ → O3 ≈ 50,5%, đỏ.
