# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**. Việc chính thiết kế 4 mức: **Tự động kiểm tra điều kiện và xử lý yêu cầu hoàn phí giao hàng trễ/hỏng (`noi_dia` và `hang_nang`)**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc ticket, tra DB tracking và bảng giá, soạn đề xuất tiền hoàn cùng nháp thư trả lời | NV CSKH xem 100% đề xuất, tự bấm duyệt chi trên sổ cái rồi gửi khách | Không cần: điểm xuất phát | Dữ liệu: DB tracking nội bộ và bộ đề 28 ca `v2`. Hạ tầng: 9 event có `trace_id`, hàng chờ duyệt. Tuân thủ: chặn 3 trường PII (`phone`, `street`, `customer_note`) và hiện thông báo AI (Điều 11 Luật AI VN). Con người: 4–20 NV CSKH pilot đã được hướng dẫn | 100% | NV CSKH |
| Mức 1 · Hỗ trợ có duyệt | Tự xử lý đơn `noi_dia` ≤ 100.000 đ có tracking khớp điều kiện; ca > 100.000 đ, `hang_nang` hoặc thiếu chứng cứ thì soạn nháp đẩy sang người duyệt | Duyệt mẫu ngẫu nhiên các ca AI tự làm và duyệt 100% ca > 100.000 đ, `hang_nang` hoặc ca AI báo chưa chắc | Hoàn sai = 0 và lộ PII = 0 trên ≥ 500 ca (lỗi thật < 0,6% theo Quy tắc ba), tỷ lệ sửa/bỏ < 25%. Trưởng vận hành CSKH xác nhận | Dữ liệu: bộ đề chuẩn ≥ 500 ca thật đã ẩn danh, ghi đủ `review_minutes`. Hạ tầng: khóa chống hoàn trùng, đợi sổ cái xác nhận mới báo hoàn, rollback ≤ 60 phút. Tuân thủ: lưu log đủ 100% phiên. Con người: phân công NV duyệt và trộn 5% ca lỗi giả để tránh duyệt qua loa | 50% | NV CSKH (`NV-HANH`) |
| Mức 2 · Tự động một phần | Tự hoàn phí trọn gói đơn `noi_dia` và `hang_nang` ≤ 200.000 đ; đẩy sang người khi có tranh chấp, chứng cứ mờ hoặc vượt ngưỡng rủi ro | Xử lý 100% ca chuyển lên, kiểm ngẫu nhiên 10% ca tự động và Kế toán đối soát 100 đơn/tuần | Hoàn sai = 0 và lỗi hãng oan = 0 trên ≥ 1.000 ca (lỗi thật < 0,3% theo Quy tắc ba), mở lại 7 ngày < 4,5%, chi phí biến đổi ≤ 8.000 đ/việc. Trưởng vận hành CSKH và Kế toán trưởng xác nhận | Dữ liệu: tự làm mới cache bảng giá và dữ liệu tracking hằng ngày. Hạ tầng: cảnh báo tự động khi chạm ngưỡng dừng và màn hình đối soát sổ cái. Tuân thủ: hồ sơ phân loại rủi ro Luật AI VN (Điều 9) và đồng ý DLCN (NĐ 356/2025) đã được Pháp lý ký duyệt. Con người: trực xử lý ca chuyển lên và duy trì kỹ năng duyệt định kỳ | 15% | NV CSKH và Kế toán |
| Mức 3 · Tự động có giám sát | Tự xử lý toàn bộ `noi_dia` và `hang_nang` trong trần chi 1,5 triệu đ/ngày; tự hạ về Mức 2 hoặc Mức 0 nếu bật cảnh báo | Theo dõi bảng chỉ số trực tiếp, xử lý ngoại lệ/khiếu nại và duyệt ca vượt trần chi | Hoàn sai = 0 trên ≥ 3.000 ca (lỗi thật < 0,1% theo Quy tắc ba), mở lại 7 ngày < 3,5%, tỷ lệ khiếu nại < 1% và CSAT ≥ 90%. Giám đốc vận hành và Pháp lý xác nhận | Dữ liệu: bộ đề hồi quy ≥ 1.000 ca cập nhật theo chính sách hoàn phí mới. Hạ tầng: ngắt mạch tự động theo trần tiền và kiểm toán log định kỳ. Tuân thủ: rà soát tuân thủ 6 tháng/lần theo Luật AI VN. Con người: Trưởng ca CSKH trực giám sát, có toàn quyền bấm dừng | 5% | Trưởng ca CSKH |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 205
- Chi phí hạ tầng, công cụ khác mỗi việc: 70
- Số phút mỗi lần duyệt: 4
- Chi phí một giờ của người duyệt: 120.000
- Doanh thu hoặc giá trị mỗi việc: 12.000
- Nguồn các số trên: [K5-L3B-DAY13-369-LaunchEconomics](https://github.com/Limdim1604/K5-L3B-DAY13-369-LaunchEconomics) (`report/team/bang_chi_phi.md` mục A2 và `du_lieu_va_cong_thuc.md`): token 245.585 đ ÷ 1.200 yc ≈ 205 đ/việc; công cụ 84.000 đ ÷ 1.200 yc = 70 đ/việc (tách riêng chi phí cố định 40 triệu đ/tháng); chi phí người duyệt 2.000 đ/phút = 120.000 đ/giờ; giá trị tiết kiệm so với làm thủ công 6 phút × 2.000 đ/phút = 12.000 đ/việc; số phút duyệt nháp AI ước lượng 4 phút/ca dựa trên mốc 6 phút thủ công (sẽ đo lại bằng log `review_minutes` thật ở tầng Bây giờ).

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 8.275 | 31% |
| Mức 1 | 50% | 4.275 | 64% |
| Mức 2 | 15% | 1.475 | 88% |
| Mức 3 | 5% | 675 | 94% |

- Kết luận từ bảng C: Biên lợi nhuận biến đổi qua ngưỡng ≥ 60% ngay từ **Mức 1 (64%)**, cao hơn hẳn **Mức 0 (31%)**. Vì vậy chỉ nên giữ Mức 0 ngắn để làm xong bộ đề 500 ca và khóa chống lỗi chìm; đích chính trong 6 tháng đầu là **Mức 1–2 (64%–88%)**, còn **Mức 3 (94%)** để dài hạn khi đủ 3.000 ca. Với chi phí cố định 40 triệu đ/tháng (tách riêng ngoài biến phí), ở Mức 1 (lãi đóng góp 7.725 đ/việc) cần khoảng 5.178 việc/tháng và ở Mức 2 (10.525 đ/việc) cần khoảng 3.801 việc/tháng để hòa vốn, hoàn toàn vừa sức với quy mô khoảng 45.000 yêu cầu/tháng của LogiX-VN.
