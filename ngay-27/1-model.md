# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Nhà xe trả 1.200đ cho mỗi phút đàm thoại bot xử lý; nền tảng phần mềm bán vé không trả mà nhận lại 50% doanh thu từ nhà xe nó giới thiệu. Người ký hợp đồng và thanh toán hôm nay là nhà xe.
- Ai dùng: Hành khách gọi hotline của nhà xe và nói chuyện trực tiếp với bot để đặt vé. Họ không trả tiền cho chúng tôi và không phải người ký hợp đồng.
- Chạm người dùng cuối: Có trung gian (nền tảng giới thiệu nhà xe, nhà xe sở hữu hotline). Chúng tôi vẫn chạm hành khách trực tiếp qua chính cuộc gọi: bot của chúng tôi nghe, nói và chốt vé, và chúng tôi giữ log cuộc gọi, bản ghi âm, kết quả đặt vé. Thương hiệu hành khách nghe là của nhà xe, không phải của chúng tôi.

## Câu chốt loại

- Loại: B2B2C
- Câu chốt: Chúng tôi là B2B2C vì tiền đến từ nhà xe (do nền tảng phần mềm bán vé giới thiệu và chia 50% doanh thu), người dùng thật là hành khách gọi hotline của nhà xe, và chúng tôi chạm được họ qua chính cuộc gọi do bot xử lý cùng log, bản ghi âm và kết quả đặt vé của từng cuộc gọi.

## Bộ chỉ số của mô hình: đo được hay chưa

Lưu ý: bảng dựng từ các chỉ số B2B2C mà đề và thuật ngữ Day 27 nêu (partner activation, time-to-first-value, lãi gộp sau chia, chi phí AI); **chưa đối chiếu từng dòng với slide "Bộ chỉ số B2B2C" của deck** vì chưa có deck lúc làm bài.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Partner activation: % nhà xe được nền tảng giới thiệu đã có vé đặt thành công qua bot | Chưa đo được, làm được trong 2 tuần | Danh sách giới thiệu kèm ngày ký nằm ở CRM; cần ghép với log tổng đài theo mã nhà xe (log hiện chưa gắn mã nhà xe ở mọi cuộc gọi) |
| Time-to-first-value: số ngày từ lúc nhà xe ký tới vé đầu tiên đặt qua bot | Chưa đo được, làm được trong 2 tuần | Cùng phép ghép trên: ngày ký (CRM) và thời điểm vé đầu tiên (log tổng đài) |
| Số nhà xe nền tảng giới thiệu mỗi tuần | Đo được hôm nay | CRM: danh sách giới thiệu từ nền tảng |
| Tỷ lệ cuộc gọi bot tự chốt được vé | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện "vé đã ghi vào phần mềm nhà xe" (qua API tích hợp đã làm) vào log từng cuộc gọi |
| Tỷ lệ cuộc gọi chuyển sang nhân viên nhà xe | Đo được hôm nay | Log tổng đài có cờ chuyển máy |
| Phút đàm thoại tính tiền mỗi tháng | Đo được hôm nay | Log tổng đài và hoá đơn gửi nhà xe |
| Chi phí AI mỗi phút (nhận giọng nói, mô hình ngôn ngữ, đọc giọng nói, tổng đài) | Đo được hôm nay | Hoá đơn các nhà cung cấp chia cho phút trong log; Khối 1 ghi 380đ/phút |
| Doanh thu ròng mỗi phút sau chia | Đo được hôm nay | Hoá đơn gửi nhà xe trừ phần chia cho nền tảng (bảng đối soát), chia cho phút AI đã chạy |
| Lãi gộp sau chia | Đo được hôm nay | Khối 1 (1.200đ, 50%, 380đ) và sổ đối soát tháng |
| Tỷ lệ nhà xe còn dùng bot sau 4 tuần | Chưa đo được, làm được trong 2 tuần | Cần chờ đợt nhà xe kích hoạt đầu tiên đủ 4 tuần; công thức và nguồn (log theo mã nhà xe) đã có |
| Hài lòng của hành khách sau cuộc gọi | Chưa đo được, làm được trong 2 tuần | Thêm câu hỏi bấm 1 phím ở cuối cuộc gọi |
| Hành khách quay lại đặt vé lần 2 | Chưa biết cách đo | Chỉ có số điện thoại làm định danh; dùng số điện thoại để nối các lần gọi cần nhà xe đồng ý về dữ liệu cá nhân, chưa rõ hợp đồng cho phép không |
