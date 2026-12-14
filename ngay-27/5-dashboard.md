# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Tổng đài AI đặt vé bán qua nền tảng phần mềm nhà xe (bài C)
- Loại: B2B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Partner activation 14 ngày · hiện 1/14 ≈ 7% (5/14 ≈ 36% sau 60 ngày) · XÁM (ngưỡng TỰ ĐO chưa có mốc, mốc ngày 24/01/2027)

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Partner activation 14 ngày | 1/14 ≈ 7% (chỉ 1 nhà xe có cuộc gọi thật trong 14 ngày: 9 ngày; 4 nhà xe kia 21–75 ngày; 9/14 chưa chạy). Khối 2 cho cuộc gọi thật, chưa cho vé | ≥ mốc / thấp hơn mốc tới 1/4 / thấp hơn mốc quá 1/4 | TỰ ĐO, chưa có mốc | G1 | XÁM |
| BÁO SỚM | L2 | Tỷ lệ bot tự chốt vé | Khối 2 không có số vé; chỉ biết ≤ 69% vì 31% cuộc gọi bị chuyển người | ≥ mốc / thấp hơn mốc tới 1/4 / thấp hơn mốc quá 1/4 | TỰ ĐO, chưa có mốc | G1 | XÁM |
| VẬN HÀNH | O1 | Chi phí AI mỗi phút | Khối 2 không có hoá đơn; Khối 1 giả định 380đ (Vàng) nhưng chưa đo | ≤ 360đ / 361–380đ / > 380đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O2 | Doanh thu ròng mỗi phút sau chia | 1.200 × 50% = 600đ/phút; Khối 2 không nêu phút tặng hay chiết khấu | ≥ 634đ / 600–633đ / < 600đ | TỰ TÍNH | G2 | VÀNG |
| VẬN HÀNH | O3 | Tỷ lệ chuyển sang nhân viên | 31%; hai nhà xe phàn nàn bot "nói dài" | ≤ mốc / cao hơn mốc tới 1/4 / cao hơn mốc quá 1/4 | TỰ ĐO, chưa có mốc | G1 | XÁM |
| KẾT QUẢ | G1 | Phút tính tiền mỗi tháng | 41.000 + 12.000 + 9.000 + 3.000 + 1.000 = 66.000 phút; mốc 2 tháng = (38.000 + 66.000) ÷ 2 = 52.000; 66.000 ≥ 52.000 | ≥ mốc / thấp hơn mốc tới 1/4 / thấp hơn mốc quá 1/4 | TỰ ĐO | — | XANH |
| KẾT QUẢ | G2 | Lãi gộp sau chia | Cần O1 thật; nếu O1 đúng 380đ thì (600 − 380) ÷ 600 ≈ 36,7% | ≥ 40% / 36,7% – dưới 40% / < 36,7% | TỰ TÍNH | — | XÁM |

Đọc nhanh: G1 xanh che một bảng gần như toàn XÁM. 41.000/66.000 ≈ 62% số phút đến từ một nhà xe, và 9/14 nhà xe được giới thiệu chưa chạy sau 60 ngày.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 thấp hơn mốc quá 1/4 TRONG 2 đợt ký liên tiếp VÀ mỗi đợt ≥ 8 nhà xe THÌ dừng nhận nhà xe mới từ nền tảng 2 tuần, gọi từng nhà xe đã ký chưa chạy để sửa 2 bước kẹt nhiều nhất KHÔNG THÌ không ký thêm nền tảng, không xin thêm danh sách nhà xe.
2. NẾU L2 thấp hơn mốc quá 1/4 TRONG 2 tuần VÀ ≥ 300 cuộc gọi/tuần THÌ nghe lại 30 cuộc gọi không chốt, sửa kịch bản cho 3 loại lỗi nhiều nhất KHÔNG THÌ không đổi sang mô hình hay giọng đọc đắt hơn.
3. ⏹ NẾU O1 > 380đ/phút TRONG 2 tuần THÌ dừng bật bot cho nhà xe mới, tự ngắt cuộc gọi im lặng quá 20 giây, đọc lại thông tin vé một lần KHÔNG THÌ không chạy thêm phút để bù bằng số lượng.
4. ⏹ NẾU O2 < 600đ/phút TRONG 2 tuần THÌ ngừng tặng phút và chiết khấu, tách phút thử sang số tổng đài riêng KHÔNG THÌ không giảm giá hay tặng phút để giữ nhà xe.
5. NẾU G2 < 36,7% TRONG 1 tháng đóng sổ THÌ gửi nền tảng đề xuất giảm phần chia 50% xuống 47% kèm bảng O1, O2, G2 KHÔNG THÌ không cắt chất lượng giọng khi chưa kiểm O3 và L2.

- GUARDRAIL: Khi đẩy O1 xuống, O3 không được cao hơn mốc quá 1/4 và L2 không được thấp hơn mốc quá 1/4 trong 2 tuần sau thay đổi, vượt thì hoàn tác; khi đẩy L1 lên, O2 không được dưới 600đ/phút.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2. Theo ngưỡng đã commit, hôm nay chưa luật nào đủ điều kiện: O2 = 600đ đang Vàng, không dưới 600đ; G1 Xanh; L1, L2, O1, O3 chưa có số đo hoặc chưa có mốc. Luật 2 là luật sớm nhất có thể chạy: mốc L2 có ngày 28/12/2026, cần 2 tuần đỏ nên sớm nhất 11/01/2027. Khối 2 đã báo trước: 31% cuộc gọi bị chuyển người và hai nhà xe phàn nàn bot "nói dài".

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L2 · % cuộc gọi bot tự chốt vé | Có mốc L2 tính trên ≥ 2 tuần, mỗi tuần ≥ 300 cuộc gọi có cột "vé đã ghi" | File xuất log tổng đài có cột vé ghép từ API phần mềm nhà xe, và bảng tính mốc | FIX: gắn sự kiện vé vào log trong 1 tuần, lùi mốc L2 tối đa 2 tuần |
| Ngày 60 (12/02/2027) | O1 Chi phí AI mỗi phút | ≤ 380đ/phút trong tháng 1/2027 | Hoá đơn 4 nhà cung cấp tháng 1/2027 chia cho tổng phút trong log | FIX: đổi nhà cung cấp nhận giọng nói hoặc giọng đọc rẻ hơn, giữ guardrail O3 và L2 |
| Ngày 90 (14/03/2027) | G2 Lãi gộp sau chia | ≥ 40% trong tháng 2/2027 | Sổ đối soát tháng 2/2027 với nền tảng và hoá đơn nhà cung cấp | KILL kênh nền tảng: ngừng nhận nhà xe qua nền tảng, bán thẳng cho nhà xe (giữ 1.200đ, lãi gộp (1.200 − 380) ÷ 1.200 ≈ 68%) |

- KILL CRITERIA: Nếu đến ngày 14/03/2027 G2 vẫn dưới 36,7% hai tháng liền và nền tảng không chấp nhận phần chia ≤ 47%, chúng tôi dừng kênh nền tảng và không nhận thêm nhà xe qua kênh này.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Partner activation 14 ngày | Ghép ngày ký (CRM) với vé đầu tiên trong log theo mã nhà xe; đo 2 đợt ký để có mốc | 24/01/2027 |
| L2 · Tỷ lệ bot tự chốt vé | Gắn sự kiện "vé đã ghi" từ API phần mềm nhà xe vào log từng cuộc gọi | 28/12/2026 |
| O1 · Chi phí AI mỗi phút | Hoá đơn 4 nhà cung cấp (nhận giọng nói, mô hình ngôn ngữ, giọng đọc, tổng đài) chia cho phút trong log | 28/12/2026 |
| O3 · Tỷ lệ chuyển sang nhân viên | Có số 31% nhưng chưa có mốc: đo 2 tuần, bỏ cuộc gọi chuyển theo kịch bản cố định của nhà xe | 28/12/2026 |
| G2 · Lãi gộp sau chia | Cần O1 thật của tháng và sổ đối soát với nền tảng | 14/01/2027 |
