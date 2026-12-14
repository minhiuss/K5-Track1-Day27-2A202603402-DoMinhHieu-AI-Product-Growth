# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Khai thật: vì thiếu thời gian, tôi nhờ Claude (Claude Code) **viết bản nháp toàn bộ 5 trạm** từ đề, Khối 1 và Khối 2. Tôi chọn bài C, đọc lại và chịu trách nhiệm nội dung nộp.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài C · B2B2C | Tôi chọn | AI viết câu chốt theo ba câu hỏi của docs/03; tôi đọc lại: tiền từ nhà xe, người dùng là hành khách, chạm họ qua cuộc gọi |
| Bảng bộ chỉ số Trạm 1 | AI viết | Chưa đối chiếu với slide "Bộ chỉ số B2B2C" vì lúc làm bài chưa có deck; đã ghi rõ trong 1-model.md |
| Chọn 7 chỉ số, thẻ đèn, cột predicts | AI viết | Chạy `py scripts/kiem_nop_bai.py`: Trạm 2 đủ 2 báo sớm, 3 vận hành, 2 kết quả, có chỉ số chi phí AI (O1) |
| Ngưỡng TỰ TÍNH O1, O2, G2 | AI tính | Bấm lại bằng Python: 1.200 × 50% = 600; 600 × 0,6 = 360; 380 ÷ 0,6 ≈ 633,3; (600 − 380) ÷ 600 ≈ 36,7%; kiểm chéo G2 = 1 − O1 ÷ O2 |
| Bỏ nhãn NGÀNH | AI đề xuất, tôi giữ | Từ chối dùng benchmark ngành nhớ đại khái (RevenueCat, ICONIQ) vì không có deck để ghi nguồn và ngày kiểm tra; chuyển sang TỰ ĐO thay vì bịa số |
| Mẫu số lãi gộp | AI chọn | Ghi cả hai cách đọc: trên doanh thu sau chia ≈ 36,7%, trên giá đầy đủ ≈ 18,3%; chốt mẫu số sau chia trong định nghĩa G2 |
| 5 luật, guardrail | AI viết | Bản nháp đầu đề xuất chia bậc "35% từ tháng thứ 4" và "hạn mức 500 phút thử": loại cả hai vì không suy được từ Khối 1; thay bằng mức chia 47% suy từ O2, bấm lại: 1.200 × 53% = 636đ ≥ 634đ |
| Commit ngưỡng trước Khối 2 | AI làm | Commit 66f7ba3 "Tram 1-3" và push trước khi đọc docs/08; script mục "Thứ tự commit" kiểm |
| Tô màu bằng Khối 2 | AI làm | Tô theo ngưỡng đã commit, không sửa ngưỡng; chỉ số không tính được để XÁM và ghi ở "Chưa đo được"; cộng lại phút 41.000 + 12.000 + 9.000 + 3.000 + 1.000 = 66.000 |
