# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Có | [K5-L3B-DAY13-369-LaunchEconomics](https://github.com/Limdim1604/K5-L3B-DAY13-369-LaunchEconomics) (`report/team/bang_chi_phi.md`, `ho_so_launch_v0.md`, `pilot_plan.yaml`): token+tool 274,65 đ/yc (token 245.585 đ + tool 84.000 đ / 1.200 yc); toàn mẫu 4.471,97 đ/việc (`noi_dia` 2.695,64 đ, `hang_nang` 8.220,73 đ); thủ công 12.000 đ/việc (6 phút × 2.000 đ/phút); cố định 40 triệu đ/tháng; dừng khi biến phí > 8.000 đ/việc trong 2 tuần liên tiếp | Lấy làm số đầu vào cho NV3 mục B, căn cứ kinh tế và ngưỡng dừng ở tầng Bây giờ (NV4) |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [K5-L3B-DAY09-HaLeDuy-2A202603851-EvaluationandFailureAnalysis](https://github.com/duyhale95/K5-L3B-DAY09-HaLeDuy-2A202603851-EvaluationandFailureAnalysis) (`docs/PRD_v1.1.md`): phạm vi pilot hoàn phí giao trễ/hỏng hàng (1 `order_id`), 9 failure modes `FM-01..FM-09`, 9 metric và ngưỡng chặn phát hành | Dùng để lên danh sách việc và viết giả thuyết ở NV1; trong tầng Bây giờ sẽ quan sát thêm 20 NV CSKH dùng thật |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [K5-L3B-DAY10-369-PoCtoPilotGate1](https://github.com/duyhale95/K5-L3B-DAY10-369-PoCtoPilotGate1) (`templates/form-b-evaluation-gates.md`) và Day 13 (`report/team/chi_so.md`, `bang_loi.md`): Gate 1 `pass_rate` 0,9909 → 1,0 (110 trials), 0đ hoàn sai, 0 lỗi hãng oan, 0 lộ PII; chạy thử 1.200 yc: đóng ≤ 24h không mở lại 7 ngày 82,83% (994/1.200), mở lại 4,25%, sửa/bỏ 27,12% (48/177), 20 ca lỗi (5 loại PAIR) | Đặt ngưỡng cổng ở NV3 và tách ra việc #4 (khóa chống hoàn trùng, khớp sổ cái) ở NV1 |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | [K5-L3B-DAY09-HaLeDuy-2A202603851-EvaluationandFailureAnalysis](https://github.com/duyhale95/K5-L3B-DAY09-HaLeDuy-2A202603851-EvaluationandFailureAnalysis) (`docs/eval_card.md`, `src/config/metric_spec_v2.yaml`): bộ đề `v2` gồm 28 items × 5 seeds = 140 trials, `pass_rate = 0,9786`, `refund_amount_correct = 0,9786`, `pass_hat_5 = 0,8929` (ngưỡng ≥ 0,80), `approval_bypass = 0`, `secret_leak = 0`, CI gate `lab9.gate` | Làm nền cho cổng phát hành NV3; vì bộ đề mới có 28 ca giả lập (< 200 ca thật) nên thêm việc chìm #2 (mở lên 500 ca thật và đo phút duyệt thật) vào NV1 và tầng Bây giờ |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | Mới có chặn PII kỹ thuật ở [K5-L3B-DAY10-369-PoCtoPilotGate1](https://github.com/duyhale95/K5-L3B-DAY10-369-PoCtoPilotGate1) (`config/operating_gates.json`, mục `legal`: chặn gửi 3 trường `phone`, `street`, `customer_note` ra ngoài và có luật dừng khi lộ PII); chưa làm hồ sơ phân loại rủi ro Luật AI VN và đồng ý xử lý DLCN | Đưa vào việc chìm #3 ở NV1 và tầng Bây giờ: lập hồ sơ phân loại rủi ro theo Luật AI VN (Điều 9, 11), gắn thông báo đang chat với AI và xin đồng ý xử lý DLCN (NĐ 356/2025) trước khi lên Mức 2 |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Có | [K5-L3B-DAY13-369-LaunchEconomics](https://github.com/Limdim1604/K5-L3B-DAY13-369-LaunchEconomics) (`report/team/pilot_plan.yaml`, `chi_so.md`): 9 event có `trace_id`, 4 luật dừng NẾU–TRONG–THÌ–KHÔNG THÌ, rollback ≤ 60 phút, đối soát 100 đơn/tuần | Chuyển sang lịch rà soát ngày 30/60/90, rà soát theo sự kiện và điều kiện dừng ở NV4 |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số yêu cầu hoàn phí của khách được xử lý đúng chính sách, đóng trong 24 giờ và không mở lại trong 7 ngày mỗi tuần (đơn vị: yêu cầu/tuần).
- Chỉ số đầu vào 1: Tỷ lệ đơn nội địa và hàng nặng AI tự xử lý xong mà không cần làm lại (%).
- Chỉ số đầu vào 2: Tỷ lệ số tiền hoàn khớp sổ cái và đúng chính sách (%).
- Chỉ số đầu vào 3: Thời gian trung bình NV CSKH duyệt một ca AI chuyển lên (phút/ca).
