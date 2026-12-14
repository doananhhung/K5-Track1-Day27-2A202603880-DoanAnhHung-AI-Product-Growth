# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Doanh nghiệp khách hàng ký hợp đồng năm theo số ghế (120.000đ/ghế/tháng, trung bình 40 ghế); người ký séc là lãnh đạo phòng ban hoặc phòng mua hàng.
- Ai dùng: Nhân viên trong doanh nghiệp khách hàng (người tham gia họp, tạo và chia sẻ biên bản họp); người dùng không phải người trực tiếp ký séc.
- Chạm người dùng cuối: Không có trung gian phân phối; Harbor Docs bán trực tiếp cho doanh nghiệp và nhân viên đăng nhập trực tiếp vào ứng dụng Harbor Docs dưới thương hiệu Harbor Docs.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ hợp đồng năm do doanh nghiệp ký trực tiếp theo số ghế, người dùng hằng tuần là nhân viên nội bộ của chính doanh nghiệp đó chứ không đi qua đối tác phân phối trung gian.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2B" (Slide 37) của deck Day 27.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Ký xong bao nhiêu ngày thì khách thấy kết quả đo được (Time-to-first-value) | Chưa đo được, làm được trong 2 tuần | Cần chuẩn hoá sự kiện "biên bản họp thật được chia sẻ" trong log ứng dụng và nối ngày ký hợp đồng từ CRM với ngày đạt mốc 10 biên bản thật |
| Tổng cơ hội đang có ÷ chỉ tiêu doanh thu quý | Đo được hôm nay | Nằm ở báo cáo pipeline trên CRM chia cho bảng chỉ tiêu doanh thu quý của đội bán hàng |
| % hợp đồng chết ở khâu duyệt an toàn, phòng mua hàng | Đo được hôm nay | Nằm ở trường lý do đóng thất bại (Closed-Lost reason: IT Security / Procurement) trên CRM |
| % khách chạy thử rồi ký thật | Đo được hôm nay | Nằm ở báo cáo chuyển đổi giai đoạn Pilot → Closed-Won trên CRM |
| % người được cấp tài khoản thật sự dùng | Chưa đo được, làm được trong 2 tuần | Hiện mới đếm lượt đăng nhập; cần gắn sự kiện phân biệt mở app với tạo/chỉnh sửa/chia sẻ biên bản họp thật trong chu kỳ 14 ngày |
| Một khách chiếm bao nhiêu % doanh thu | Đo được hôm nay | Nằm ở sổ hợp đồng năm và báo cáo doanh thu theo từng khách hàng của bộ phận kế toán / CRM |
