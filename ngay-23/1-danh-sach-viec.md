# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Pilot tự động hoàn phí đơn `noi_dia` và `hang_nang` (tối đa 2 lần chạy) cho 20 NV CSKH LogiX-VN | Đóng ca đúng hạn 24h nhiều hơn và giữ chi phí biến đổi thấp hơn làm thủ công | Ta tin rằng chạy pilot trợ lý hoàn phí đơn `noi_dia` và `hang_nang` cho 20 NV CSKH sẽ tăng tỷ lệ đóng trong 24h không mở lại 7 ngày và hạ chi phí mỗi việc. Ta biết mình đúng khi tỷ lệ đóng ≤ 24h không mở lại đạt ≥ 76%, chi phí biến đổi ≤ 8.000 đ/việc và hoàn sai = 0 trước ngày 90. | Tỷ lệ đóng ≤ 24h không mở lại 7 ngày ≥ 76% (tăng ≥ +6 điểm từ mốc 70%), chi phí biến đổi ≤ 8.000 đ/việc, hoàn sai = 0 trước ngày 90 |
| 2 | [Việc chìm · Dữ liệu/Eval] Mở rộng bộ đề chuẩn từ 28 ca giả lập lên 500 ca thật đã ẩn danh và gắn log đo phút duyệt/làm lại thật cho đội sản phẩm và CSKH | Có đủ cỡ mẫu chấm cổng Mức 1–2 và thay con số thời gian ước lượng bằng số đo thật | Ta tin rằng làm bộ đề 500 ca thật đã ẩn danh kèm log `review_minutes`/`rework_minutes` cho đội sản phẩm và CSKH sẽ giúp đo đúng độ tin cậy và chi phí trước khi tăng mức tự động. Ta biết mình đúng khi bộ đề đạt ≥ 500 ca (2 người chấm khớp ≥ 90%) và 100% ca pilot ghi được phút thật trước ngày 30. | Bộ đề ≥ 500 ca thật (đồng thuận 2 người chấm ≥ 90%) và 100% ca pilot ghi đủ `review_minutes`/`rework_minutes` trước ngày 30 |
| 3 | [Việc chìm · Tuân thủ] Lập hồ sơ phân loại rủi ro Luật AI VN (Điều 9, 11) và luồng thông báo/đồng ý xử lý DLCN (NĐ 356/2025) cho khách hàng và Pháp lý | Đủ giấy tờ pháp lý trước khi lên Mức 2 và chặn nguy cơ lộ dữ liệu cá nhân | Ta tin rằng làm xong hồ sơ phân loại rủi ro Luật AI VN, thông báo tương tác AI và luồng đồng ý DLCN cho khách hàng và Pháp lý sẽ gỡ vướng tuân thủ khi mở rộng tự động. Ta biết mình đúng khi Pháp lý ký duyệt hồ sơ, 100% phiên hiện thông báo AI và 0 ca lộ PII trước ngày 45. | Hồ sơ phân loại rủi ro được Pháp lý ký duyệt, 100% phiên hiện thông báo AI, 0 ca lộ PII trước ngày 45 |
| 4 | Bổ sung cổng chống lỗi chìm (khóa chống hoàn trùng, chỉ báo hoàn khi sổ cái xác nhận, tự làm mới cache bảng giá) cho hệ thống hoàn phí và Kế toán | Chặn dứt điểm lỗi hoàn trùng và lệch sổ cái trước khi cho chạy pilot | Ta tin rằng thêm khóa chống hoàn trùng, đợi sổ cái xác nhận mới báo khách và tự làm mới cache bảng giá cho hệ thống hoàn phí sẽ chặn được các lỗi gây mất tiền. Ta biết mình đúng khi có 0 giao dịch hoàn trùng và 0 ca báo sai sổ cái trên ≥ 500 ca thử trước ngày 30. | 0 giao dịch hoàn trùng và 0 ca báo sai so với sổ cái trên ≥ 500 ca thử trước ngày 30 |
| 5 | Tích hợp công cụ tóm tắt hội thoại và gợi ý giọng điệu CSKH cho nhân viên duyệt ca | Rút ngắn thời gian đọc lại lịch sử chat khi duyệt ca chuyển lên và giữ đều giọng điệu | Ta tin rằng gắn công cụ tóm tắt hội thoại và gợi ý giọng điệu cho nhân viên duyệt ca sẽ giảm thời gian xử lý mỗi ca chuyển lên. Ta biết mình đúng khi thời gian duyệt giảm từ 6 phút xuống ≤ 3 phút/ca và tỷ lệ đạt chuẩn giọng điệu ≥ 90% trước ngày 120. | Thời gian duyệt trung bình ≤ 3 phút/ca và tỷ lệ đạt chuẩn giọng điệu ≥ 90% trước ngày 120 |
| 6 | Mở rộng trợ lý hoàn phí sang nhóm đơn `doi_tac` (điều khoản hợp đồng riêng) cho đội CSKH B2B | Đưa chi phí xử lý đơn đối tác xuống dưới ngưỡng kinh tế sau khi đơn nội địa đã chạy ổn | Ta tin rằng số hóa điều khoản đối tác và mở rộng trợ lý sang đơn `doi_tac` cho đội CSKH B2B sẽ hạ chi phí mỗi việc thành công và tăng tỷ lệ tự xử lý. Ta biết mình đúng khi chi phí mỗi việc thành công giảm từ 10.215 đ xuống ≤ 7.500 đ và tỷ lệ thành công ≥ 85% trước ngày 180. | Chi phí/việc thành công ≤ 7.500 đ (từ 10.215 đ) và tỷ lệ thành công ≥ 85% trước ngày 180 |
| 7 | Tự động xử lý yêu cầu hoàn phí đơn `quoc_te` (đa hãng vận chuyển, đa tiền tệ) cho đội CSKH quốc tế | Kéo chi phí xử lý đơn quốc tế xuống thấp hơn làm thủ công nếu sau này có dữ liệu chuẩn | Ta tin rằng tự động hóa đơn `quoc_te` cho đội CSKH quốc tế sẽ chỉ làm được khi có API tracking chuẩn đa hãng để giảm lỗi và chi phí. Ta biết mình đúng khi tỷ lệ thành công tăng từ 27,33% lên ≥ 80% và chi phí/việc ≤ 10.000 đ (hiện 22.515 đ > 12.000 đ thủ công) trước ngày 360 nếu mở lại. | Tỷ lệ thành công ≥ 80% (từ 27,33%) và chi phí/việc ≤ 10.000 đ trước ngày 360 (chỉ kiểm chứng nếu mở lại) |
| 8 | | | | |
| 9 | | | | |
| 10 | | | | |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 0,8 | 3 | 0,7 | 0,6 | 0,2 | 4,95 | 4 | Tự làm | Nối thẳng DB tracking và sổ cái nội bộ nên rủi ro bị nuốt thấp (0,2), đã có số chi phí Day 13 (`2.696–8.221 đ/việc`), chạy ngay sau khi xong 3 việc nền #4, #2, #3 |
| 2 | 5 | 4 | 0,8 | 2 | 0,6 | 0,5 | 0,1 | 5,89 | 2 | Tự làm | Việc chìm bắt buộc phải làm để đủ ≥ 500 ca cho cổng Mức 1–2 và thay `review_minutes` ước lượng bằng số đo thật; dùng dữ liệu riêng của LogiX-VN (rủi ro nuốt 0,1) |
| 3 | 5 | 4 | 0,8 | 2 | 0,5 | 0,4 | 0,1 | 5,51 | 3 | Tự làm | Bắt buộc về pháp lý (Điều 9, 11 Luật AI VN và NĐ 356/2025), phải xong trước khi lên Mức 2; gắn với quy trình nội bộ |
| 4 | 5 | 5 | 1 | 2 | 0,9 | 0,8 | 0,1 | 10,98 | 1 | Tự làm | Để Tự tin = 1 vì có số đo thật Day 10 (Gate 1 chặn 100% hoàn sai trên 110 trials), sẵn sàng cao (0,9/0,8), chặn thẳng rủi ro mất tiền |
| 5 | 4 | 2 | 0,8 | 2 | 0,7 | 0,5 | 0,8 | 1,54 | 5 | Mua | Việc phổ thông, rất dễ bị mô hình nền hoặc tính năng sẵn có của CRM thay thế (0,8); mua tích hợp sẵn rẻ và nhanh hơn tự xây |
| 6 | 2 | 3 | 0,5 | 3 | 0,4 | 0,3 | 0,2 | 0,61 | 6 | Chờ | Chưa số hóa điều khoản B2B, dữ liệu và bộ đánh giá còn yếu (0,4/0,3), chờ xong pilot nội địa rồi tính tiếp; xem lại ngày 90 |
| 7 | 2 | 2 | 0,5 | 5 | 0,2 | 0,2 | 0,3 | 0,20 | 7 | Không làm | Số Day 13 cho thấy chi phí giả lập tới 22.515 đ/việc (> 12.000 đ thủ công), tỷ lệ đạt chỉ 27,33% mà công sức làm lại quá lớn (5) |
| 8 | | | | | | | | | | | |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc #4 (khóa chống hoàn trùng và khớp sổ cái) đứng đầu vì có số đo thật từ Day 10 chặn 100% hoàn sai (Tự tin = 1), sẵn sàng dữ liệu 0,9, sẵn sàng đánh giá 0,8, công sức làm gọn (2) và gắn chặt sổ cái nội bộ nên rủi ro bị nuốt thấp (0,1). Bốn việc hạng 1–4 đều chọn `Tự làm` trong tầng Bây giờ theo đúng thứ tự: dựng xong nền móng (#4, #2, #3) rồi chạy pilot (#1).
