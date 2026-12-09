# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Thí điểm trợ lý AI hoàn phí đơn nội địa và hàng nặng cho 20 nhân viên CSKH LogiX-VN. Mục tiêu đóng trong 24h không mở lại ≥ 76%, 0 lỗi hoàn sai, chi phí biến đổi ≤ 8.000 đ/việc; chốt quyết định lên Mức 2 vào ngày 90. |
| 2. Ba việc chính | Bây giờ (0–3 tháng): Khóa chống hoàn trùng, bộ đề 500 ca thật, hồ sơ Luật AI và pilot Mức 0→1.<br>Tiếp theo (3–6 tháng): Lên Mức 2 (15% duyệt), mua công cụ tóm tắt, đánh giá đơn đối tác.<br>Sau này: Lên Mức 3 khi đạt 0 hoàn sai trên ≥ 3.000 ca, biên ≥ 85%. |
| 3. Cần gì | Nhân sự: 20 nhân viên CSKH pilot, 1 kỹ sư tích hợp, 2 giờ/tuần của Pháp lý và Kế toán đối soát 100 đơn/tuần. Dữ liệu: 500 ca hoàn phí thật đã ẩn danh và log phút duyệt thật. Ngân sách: biến phí ≤ 8.000 đ/việc, cố định 40 triệu đ/tháng. |
| 4. Rủi ro lớn nhất | Phút duyệt và làm lại ngoài thực tế cao hơn ước tính 4 phút, kéo biến phí vượt 8.000 đ/việc. Kiểm sớm bằng log `review_minutes` thật từ 4 nhân viên đầu tiên và chốt lại ở ngày 30 trước khi mở lên 20 người. |
| 5. Khi nào xem lại | Rà soát định kỳ ngày 30 (chốt bộ đề 500 ca, khóa sổ cái), ngày 60 (mở 10→20 người, hồ sơ Luật AI) và ngày 90 (chốt lên Mức 2 hay dừng). Rà soát đột xuất ngay khi đổi giá/ngừng mô hình, sửa chính sách hoàn phí hay quy định Luật AI. |

## B · Slide

- Link hoặc file slide: ngay-23/slide-lanh-dao.pdf

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ (khóa chống hoàn trùng, bộ đề 500 ca thật, hồ sơ Luật AI và pilot Mức 1 cho 20 nhân viên CSKH) cam kết giao vào **ngày 90**. Tầng Tiếp theo (lên Mức 2 ở mức 15% duyệt và đánh giá đơn đối tác) chốt **ngày ra quyết định là ngày 90** theo số đo pilot. Tầng Sau này (Mức 3, 5% duyệt) không hứa ngày cố định, chỉ chạy khi qua đủ cổng: 0 lỗi hoàn sai trên ≥ 3.000 ca, mở lại 7 ngày < 3,5% và biên lợi nhuận ≥ 85%. |
| Nếu sai thì sao? | Dừng ngay khi chạm ngưỡng cứng: biến phí > 8.000 đ/việc trong 2 tuần liên tiếp, mở lại 7 ngày > 6%, hoặc có ≥ 1 ca hoàn trùng/lộ PII. Lúc đó Trưởng vận hành CSKH dừng mở rộng và lùi về Mức 0 xử lý thủ công (rollback ≤ 60 phút). Nhờ kiểm sớm từ ngày 30 trên 4 nhân viên đầu tiên, cộng với trần chi 1,5 triệu đ/ngày và giới hạn pilot 90 ngày, mức lỗ tối đa luôn nằm trong tầm kiểm soát. |
