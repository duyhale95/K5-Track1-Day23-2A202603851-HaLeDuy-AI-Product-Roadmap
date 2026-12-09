# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | Bộ đề chuẩn ≥ 500 ca thật (2 người chấm khớp ≥ 90%); 100% ca pilot của 4 NV đầu tiên ghi đủ `review_minutes`; 0 hoàn trùng và 0 báo sai sổ cái trên ≥ 500 ca thử; tỷ lệ sửa/bỏ < 25%; chi phí biến đổi ≤ 8.000 đ/việc | Mở rộng pilot từ 4 lên 10 NV CSKH và duyệt lên Mức 1 (50% duyệt); nếu chưa đạt thì giữ ở 4 NV tại Mức 0 để sửa khóa sổ cái và prompt | PM và Trưởng vận hành CSKH |
| Ngày 60 | Hồ sơ phân loại rủi ro Luật AI VN (Điều 9, 11) và đồng ý DLCN (NĐ 356/2025) đã ký duyệt; 100% phiên hiện thông báo AI; 0 ca lộ PII; đóng ≤ 24h không mở lại 7 ngày ≥ 76%; mở lại 7 ngày < 4,5%; chi phí biến đổi ≤ 8.000 đ/việc (≥ 200 việc/tuần) | Mở rộng pilot từ 10 lên 20 NV CSKH; nếu vướng tuân thủ hoặc chạm ngưỡng dừng (> 8.000 đ/việc 2 tuần liên tiếp, mở lại > 6%, ≥ 1 ca hoàn trùng/lộ PII) thì dừng mở rộng và lùi về Mức 0 | Trưởng vận hành CSKH và Pháp lý |
| Ngày 90 | Hoàn sai = 0 và lỗi hãng oan = 0 trên ≥ 1.000 ca; mở lại 7 ngày < 4,5%; đóng ≤ 24h không mở lại ≥ 76%; chi phí biến đổi ≤ 8.000 đ/việc và biên Mức 1 ≥ 60% | Đi tiếp sang tầng Tiếp theo (lên Mức 2 ở 15% duyệt, mua việc #5, đánh giá việc #6 `doi_tac`); hoặc sửa tiếp ở Mức 1; hoặc dừng và lùi về Mức 0 (rollback ≤ 60 phút) | Trưởng vận hành CSKH, Kế toán trưởng và PM |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại bộ đề ≥ 500 ca thật: `pass_rate` ≥ 98%, 0 hoàn sai, 0 lộ PII, chi phí biến đổi ≤ 8.000 đ/việc và tốc độ xử lý không chậm quá 20% | Đổi sang mô hình mới nếu qua bộ đề và chi phí ngang hoặc thấp hơn; bật mô hình dự phòng hoặc giữ bản cũ nếu trượt bộ đề | PM và Kỹ sư tích hợp |
| Giá mô hình thay đổi | Chi phí mô hình/việc (mốc 205 đ/việc), tổng chi phí biến đổi/việc (≤ 8.000 đ/việc) và biên lợi nhuận bảng C theo mức (Mức 1 ≥ 60%) | Nếu giá tăng đẩy biến phí > 8.000 đ/việc thì rút gọn prompt, chuyển mô hình nhỏ hơn hoặc dừng mở rộng; nếu giá giảm ≥ 30% thì tính lại điểm hòa vốn để đẩy nhanh Mức 2 | PM và Kế toán trưởng |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | Mức trùng lặp với các việc dễ bị nuốt (việc #5 rủi ro 0,8) và chi phí mua/tích hợp so với 3 tháng tự xây | Chuyển sang `Mua` hoặc dùng sẵn tính năng trên CRM cho tác vụ phổ thông (#5); vẫn `Tự làm` phần lõi gắn sổ cái và DB tracking nội bộ (#1–#4) | PM và Trưởng vận hành CSKH |
| Quy định mới hoặc hạn tuân thủ | Điểm mới từ Luật AI VN (Điều 9, 11) hoặc NĐ 356/2025 về DLCN; 100% phiên hiện thông báo AI; 0 ca lộ PII; hạn áp dụng bắt buộc | Bổ sung kiểm soát kỹ thuật và hồ sơ bằng chứng, đặt hạn tuân thủ làm mốc chặn lên Mức 2/Mức 3; tạm dừng chạy tự động nếu chưa kịp đáp ứng | Pháp lý và PM |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Thời gian NV CSKH duyệt và sửa ca chuyển lên ngoài thực tế lâu hơn nhiều so với ước tính 4 phút/ca, kéo chi phí biến đổi vượt 8.000 đ/việc nên đắt hơn làm thủ công | Điều kiện dừng | Dòng 8 (Điều kiện dừng) tầng Bây giờ ở `3-lo-trinh-ba-tang.md` và mốc Ngày 30 đo `review_minutes` thật ở `4-ra-soat.md` |
| 2 | Xảy ra ca hoàn tiền trùng hoặc báo đã hoàn khi sổ cái chưa ghi nhận do thiếu khóa giao dịch và bộ đề quá nhỏ, gây mất tiền nên Kế toán yêu cầu dừng | Việc tầng Bây giờ | Dòng 1, 5, 6 tầng Bây giờ ở `3-lo-trinh-ba-tang.md` (việc #4 khóa chống hoàn trùng & khớp sổ cái, việc #2 bộ đề ≥ 500 ca thật trước cổng Mức 1) |
| 3 | Nhà cung cấp ngừng mô hình/tăng giá mạnh hoặc quy định Luật AI VN và NĐ 356/2025 siết chặt phân loại rủi ro khiến dự án không được mở rộng tự động | Rủi ro theo dõi | Mục A (3 dòng theo sự kiện: mô hình mới/ngừng, đổi giá mô hình, quy định mới) ở `4-ra-soat.md` và việc chìm #3 tầng Bây giờ ở `3-lo-trinh-ba-tang.md` |
