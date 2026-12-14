# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

## Luật 1 · L1 ⏹
- NẾU: L1 < 0,83 (từ D30 tới D60 mất thêm hơn 17% số người còn lại)
- TRONG: 2 đợt đăng ký liên tiếp
- VÀ: mỗi đợt ≥ 200 người, để vài người lẻ không làm lệch tỷ lệ quá 1 điểm %
- THÌ: dừng toàn bộ quảng cáo trong 3 tuần; gọi hoặc khảo sát 20 người rơi gần nhất để hỏi vì sao họ không dùng nữa; dồn cả đội sửa trải nghiệm tuần đầu của người mới
- KHÔNG THÌ: không tăng tiền quảng cáo để bù số người rơi, vì đó là đổ nước vào thùng thủng

## Luật 2 · L3
- NẾU: L3 > 0,65
- TRONG: 2 kỳ 30 ngày liên tiếp, không chồng nhau
- VÀ: nhóm 10% có ≥ 30 người, để một hai người dùng cực nặng không kéo lệch trung bình
- THÌ: tách tiền AI theo từng cuộc họp để tìm nguồn tốn (họp dài, xử lý lại nhiều lần…); đặt giới hạn số giờ họp mỗi tháng cho gói 99.000đ; mở một gói riêng giá cao hơn cho người cần dùng nhiều
- KHÔNG THÌ: không tăng giá gói 99.000đ cho tất cả mọi người, vì như vậy là mất 90% người dùng nhẹ để cứu phần lãi mà 10% người dùng nặng làm hỏng

## Luật 3 · O3 ⏹
- NẾU: O3 > 36,4%
- TRONG: 2 kỳ 30 ngày liên tiếp, không chồng nhau
- THÌ: tách tử số và mẫu số trước: nếu tiền AI cho người miễn phí không tăng mà doanh thu trả tiền giảm thì chạy Luật 4 thay vì cắt gói miễn phí; nếu tiền AI miễn phí tăng thì dừng các chiến dịch quảng cáo chỉ kéo người đăng ký miễn phí và giới hạn gói miễn phí cho người đăng ký mới trước (mỗi cuộc họp tối đa 30 phút, vẫn giữ 3 cuộc/tháng)
- KHÔNG THÌ: không xoá hẳn gói miễn phí, vì người dùng cần thử trước mới chịu trả tiền; bỏ gói miễn phí sẽ kéo L2 và O1 sụp theo

## Luật 4 · O2
- NẾU: O2 > 5,6% (vàng hoặc đỏ — bắt cả trường hợp vàng kéo dài)
- TRONG: 2 tháng liên tiếp
- VÀ: ≥ 200 người trả tiền vào đầu tháng
- THÌ: tách số huỷ thành "tự huỷ" và "thanh toán lỗi"; với thanh toán lỗi: bật email nhắc cập nhật thẻ và trừ tiền lại sau 3 ngày; với tự huỷ: thêm một câu hỏi ngắn "vì sao bạn huỷ?" ngay lúc bấm huỷ và gọi 10 người huỷ gần nhất
- KHÔNG THÌ: không giảm giá hay tặng tháng miễn phí để níu người sắp huỷ, vì muốn hoàn vốn trong 6 tháng mỗi tháng cần lãi 420.000 ÷ 6 = 70.000đ, Keeply lãi 71.000đ nên chỉ dư 1.000đ/tháng; giảm giá hơn mức đó là trượt G2

## Luật 5 · O1
- NẾU: O1 < 3%
- TRONG: 3 đợt đăng ký liên tiếp
- VÀ: mỗi đợt ≥ 500 người (ở 3% là khoảng 15 người trả tiền; ít hơn thì 1–2 người đã làm lệch tỷ lệ nhiều)
- THÌ: đặt màn hình mời nâng cấp ngay sau khi người dùng xem xong biên bản cuộc họp miễn phí thứ 3 (lúc họ vừa thấy giá trị, không chặn giữa chừng); gọi 10 người đã dùng hết 3 cuộc mà không mua để hỏi lý do
- KHÔNG THÌ: không hạ giá gói xuống dưới 99.000đ, vì lãi mỗi tháng chỉ dư 1.000đ so với mức 70.000đ cần để hoàn vốn trong 6 tháng

## Guardrail

- Khi đẩy O1 lên (màn hình nâng cấp, nhắc mua), O2 của nhóm người mới mua không được vượt 5,6%; vượt thì phần O1 tăng không tính là thắng, vì đó là ép người chưa sẵn sàng mua rồi họ huỷ ngay.
- Khi siết chi phí AI theo Luật 2 và Luật 3 (giới hạn giờ họp, giới hạn gói miễn phí), L1 không được xuống dưới 0,83 và O1 không được xuống dưới 3%; chạm mức đó thì gỡ giới hạn vừa đặt, vì cắt chi phí mà đuổi người dùng đi thì không tính là tiết kiệm.
- Khi tăng tiền quảng cáo, G2 (hoàn vốn) của các đợt khách mới không được vượt 6 tháng, tức CAC không quá 426.000đ khi lãi 71.000đ/tháng; vượt thì không tăng ngân sách tiếp, vì O1 hay số đăng ký tăng mà mỗi khách mới khó hoàn vốn hơn thì không tính là thắng.
