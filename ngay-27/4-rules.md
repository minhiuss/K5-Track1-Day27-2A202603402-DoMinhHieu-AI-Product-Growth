# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

Phản xạ sai hay gặp của B2B2C là **ký thêm đối tác** (hoặc xin nền tảng đẩy thêm nhà xe) để lấp một con số xấu. Ba trong năm luật chặn đúng phản xạ đó hoặc biến thể của nó (tặng phút, giảm giá để có thêm nhà xe).

## Luật 1 · L1 Partner activation ⏹
- NẾU: L1 thấp hơn mốc TỰ ĐO quá 1/4 (mức Đỏ)
- TRONG: 2 đợt ký liên tiếp (4 tuần)
- VÀ: mỗi đợt có ≥ 8 nhà xe được giới thiệu đã ký
- THÌ: Dừng nhận nhà xe mới từ danh sách giới thiệu của nền tảng trong 2 tuần; gọi cho từng nhà xe đã ký mà chưa có vé qua bot để ghi lại bước bị kẹt (cấu hình hotline, đồng bộ lịch chạy, nhân viên chưa chuyển cuộc gọi sang bot) và sửa 2 bước kẹt nhiều nhất
- KHÔNG THÌ: Không ký thêm nền tảng đối tác mới và không xin nền tảng đẩy thêm danh sách nhà xe khi nhà xe đã ký còn chưa chạy

## Luật 2 · L2 Tỷ lệ bot tự chốt vé
- NẾU: L2 thấp hơn mốc TỰ ĐO quá 1/4 (mức Đỏ)
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần ≥ 300 cuộc gọi có ý đặt vé
- THÌ: Nghe lại 30 cuộc gọi không chốt được vé của tuần gần nhất, xếp lỗi theo loại (nhận sai tên bến, sai giờ chạy, hết chỗ mà không gợi ý chuyến khác) và sửa kịch bản cho 3 loại lỗi nhiều nhất trước thứ Sáu
- KHÔNG THÌ: Không đổi sang mô hình ngôn ngữ hay giọng đọc đắt hơn để "chữa" tỷ lệ chốt khi chưa biết lỗi nằm ở đâu, vì việc đó đẩy O1 lên ngay

## Luật 3 · O1 Chi phí AI mỗi phút ⏹
- NẾU: O1 > 380đ/phút (mức Đỏ)
- TRONG: 2 tuần liên tiếp
- THÌ: Dừng bật bot cho nhà xe mới tới khi O1 về ≤ 380đ; cắt phút lãng phí bằng cách tự ngắt cuộc gọi im lặng quá 20 giây và giới hạn câu đọc lại thông tin vé còn một lần
- KHÔNG THÌ: Không chạy thêm phút để "bù bằng số lượng": mỗi phút đang lời ít hơn kế hoạch, thêm phút chỉ phóng to khoản thiếu

## Luật 4 · O2 Doanh thu ròng mỗi phút sau chia ⏹
- NẾU: O2 < 600đ/phút (mức Đỏ)
- TRONG: 2 tuần liên tiếp
- THÌ: Ngừng mọi gói tặng phút và chiết khấu cho nhà xe mới; tách phút thử và phút nội bộ sang một số tổng đài riêng để tính và chặn riêng, không lẫn vào phút của nhà xe
- KHÔNG THÌ: Không giảm giá hay tặng thêm phút để giữ hoặc kéo nhà xe, kể cả khi nền tảng đề nghị làm vậy để ký nhanh hơn

## Luật 5 · G2 Lãi gộp sau chia
- NẾU: G2 < 36,7% (mức Đỏ)
- TRONG: 1 tháng đóng sổ
- THÌ: Gửi nền tảng đề xuất đàm phán lại phần chia từ 50% xuống 47% (chúng tôi giữ 1.200 × 53% = 636đ/phút, vừa trên mức 634đ của O2), kèm bảng O1, O2, G2 của tháng làm bằng chứng
- KHÔNG THÌ: Không cắt chất lượng nhận giọng nói hay giọng đọc để đẩy lãi gộp lên khi chưa kiểm guardrail O3 và L2

## Guardrail

- Khi đẩy O1 (chi phí AI mỗi phút) xuống: O3 (tỷ lệ chuyển sang nhân viên) không được cao hơn mốc TỰ ĐO quá 1/4 và L2 không được thấp hơn mốc quá 1/4 trong 2 tuần sau thay đổi; vượt một trong hai thì hoàn tác thay đổi đó, khoản tiết kiệm không tính là thắng.
- Khi đẩy L1 (kích hoạt nhà xe) lên: O2 không được xuống dưới 600đ/phút; kích hoạt có được nhờ tặng phút không tính là kích hoạt thật.
