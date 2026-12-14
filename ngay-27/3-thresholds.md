# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Khối 1 (bài C) dùng cho mọi phép tính: nhà xe trả **1.200đ/phút**; chia cho nền tảng **50%**; chi phí AI **380đ/phút**; mục tiêu công ty **lãi gộp sau chia ≥ 40%**.

Không dùng nhãn NGÀNH: lúc làm bài chưa có deck Day 27 nên không có benchmark có nguồn để ghi; không bịa số ngành. Chỉ số không suy được từ Khối 1 thì dùng TỰ ĐO. Với TỰ ĐO, "mốc" = trung bình 2 chu kỳ đo đầu tiên; ô màu ghi mức so với mốc đó, và trước ngày có mốc thì đèn là XÁM.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Partner activation 14 ngày | chưa có mốc · sau đó ≥ mốc | chưa có mốc · sau đó thấp hơn mốc tới 1/4 | chưa có mốc · sau đó thấp hơn mốc quá 1/4 | TỰ ĐO: chưa có mốc, đo 2 đợt ký từ 14/12/2026, dự kiến có mốc ngày 24/01/2027 | Không có benchmark có nguồn; mọi phút tính tiền đều đến từ nhà xe đã kích hoạt nên lệch dưới 1/4 mốc trong một đợt nhỏ dễ là nhiễu của 1–2 nhà xe, còn lệch quá 1/4 là kênh giới thiệu đang hỏng |
| L2 | Tỷ lệ bot tự chốt vé | chưa có mốc · sau đó ≥ mốc | chưa có mốc · sau đó thấp hơn mốc tới 1/4 | chưa có mốc · sau đó thấp hơn mốc quá 1/4 | TỰ ĐO: chưa có mốc, đo 2 tuần từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Doanh thu tính theo phút nên tỷ lệ này không đổi lãi gộp của chúng tôi, nhưng là lý do nhà xe giữ bot; không có số suy được từ Khối 1 nên phải đo |
| O1 | Chi phí AI mỗi phút | ≤ 360đ/phút | 361–380đ/phút | > 380đ/phút | TỰ TÍNH: xem phép tính O1 | 360đ là mức tối đa để lãi gộp sau chia đạt 40%; 380đ là mức Khối 1 đang giả định, vượt nó là xấu hơn cả kế hoạch |
| O2 | Doanh thu ròng mỗi phút sau chia | ≥ 634đ/phút | 600–633đ/phút | < 600đ/phút | TỰ TÍNH: xem phép tính O2 | Với chi phí AI 380đ thì cần ≥ 634đ ròng mỗi phút mới đạt 40%; dưới 600đ nghĩa là đang mất tiền vì phút tặng, phút thử hoặc chiết khấu ngoài hợp đồng |
| O3 | Tỷ lệ chuyển sang nhân viên | chưa có mốc · sau đó ≤ mốc | chưa có mốc · sau đó cao hơn mốc tới 1/4 | chưa có mốc · sau đó cao hơn mốc quá 1/4 | TỰ ĐO: chưa có mốc, đo 2 tuần từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Là guardrail khi cắt chi phí AI: chuyển máy nhiều lên nghĩa là nhà xe vừa trả phút bot vừa tốn nhân viên, sớm muộn sẽ tắt bot |
| G1 | Phút tính tiền mỗi tháng | chưa có mốc · sau đó ≥ mốc | chưa có mốc · sau đó thấp hơn mốc tới 1/4 | chưa có mốc · sau đó thấp hơn mốc quá 1/4 | TỰ ĐO: chưa có mốc, đo 2 tháng từ 14/12/2026, dự kiến có mốc ngày 14/02/2027 | Khối 1 không cho chi phí cố định hay runway nên không suy được sản lượng tối thiểu; phải lấy phút của chính mình làm mốc |
| G2 | Lãi gộp sau chia | ≥ 40% | 36,7% – dưới 40% | < 36,7% | TỰ TÍNH: xem phép tính G2 | 40% là mục tiêu công ty; 36,7% là lãi gộp đúng theo Khối 1, rơi dưới nó nghĩa là kinh tế đơn vị đã xấu hơn kế hoạch |

## Phép tính TỰ TÍNH

Mẫu số của lãi gộp là **doanh thu sau khi chia cho nền tảng** (doanh thu chúng tôi thật sự giữ). Nếu tính trên giá đầy đủ 1.200đ thì lãi gộp chỉ còn (1.200 − 600 − 380) ÷ 1.200 ≈ 18,3%; bài chọn mẫu số sau chia và ghi rõ trong định nghĩa G2.

### O1

- Doanh thu ròng mỗi phút = 1.200 × (1 − 50%) = 600đ
- Muốn lãi gộp sau chia ≥ 40% thì chi phí AI mỗi phút ≤ 600 × (1 − 40%) = 360đ
- Khối 1 đang giả định 380đ/phút, tức lãi gộp = (600 − 380) ÷ 600 ≈ 36,7%: **đã dưới mục tiêu ngay trong kế hoạch**
- Vậy: Xanh ≤ 360đ (đạt mục tiêu) · Vàng 361–380đ (giữa mục tiêu và kế hoạch) · Đỏ > 380đ (xấu hơn kế hoạch)

### O2

- Với chi phí AI 380đ/phút, muốn lãi gộp ≥ 40% thì doanh thu ròng mỗi phút ≥ 380 ÷ (1 − 40%) ≈ 633,3đ, làm tròn lên 634đ
- Hợp đồng hiện tại cho đúng 1.200 × 50% = 600đ mỗi phút tính tiền
- Mọi phút bot chạy mà không thu tiền (tặng, thử, chiết khấu) kéo số này xuống dưới 600đ
- Vậy: Xanh ≥ 634đ (cần tăng giá hoặc đổi tỷ lệ chia) · Vàng 600–633đ (đúng hợp đồng) · Đỏ < 600đ (đang rò tiền ngoài hợp đồng)

### G2

- Lãi gộp sau chia theo Khối 1 = (600 − 380) ÷ 600 ≈ 36,7%
- Mục tiêu công ty = 40%
- Kiểm chéo: G2 = 1 − O1 ÷ O2; với O1 = 360đ, O2 = 600đ thì G2 = 1 − 360 ÷ 600 = 40%
- Vậy: Xanh ≥ 40% · Vàng 36,7% – dưới 40% · Đỏ < 36,7%
