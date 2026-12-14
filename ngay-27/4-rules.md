# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 (TTFV) > 60 ngày
- TRONG: 3 khách triển khai gần nhất
- THÌ: Dừng nhận hợp đồng triển khai toàn công ty mới trong 3 tuần và cắt phạm vi chạy thử xuống đúng 1 việc, 1 phòng ban tới khi TTFV giảm xuống dưới 30 ngày
- KHÔNG THÌ: Không tuyển thêm nhân viên bán hàng hay đẩy thêm hợp đồng vào phễu triển khai đang tắc

## Luật 2 · L2 ⏹
- NẾU: L2 (% hợp đồng rớt khâu duyệt an toàn và mua hàng) > 20%
- TRONG: 1 quý (12 tuần liên tiếp)
- VÀ: có ít nhất 5 cơ hội đã bước vào vòng duyệt bảo mật hoặc mua hàng
- THÌ: Dừng chào bán mới cho nhóm doanh nghiệp lớn trong 2 tuần để hoàn thiện bộ hồ sơ bảo mật, phân quyền và bằng chứng tuân thủ dữ liệu (Day 28)
- KHÔNG THÌ: Không giảm giá hợp đồng hay chiết khấu để cứu deal vì hợp đồng chết ở khâu bảo mật chứ không chết vì giá

## Luật 3 · L3
- NẾU: L3 (chi phí AI mỗi ghế đang dùng quy đổi tháng) > 35.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: trên ít nhất 3 khách hàng đang hoạt động
- THÌ: Cắt gọn prompt tóm tắt, định tuyến các cuộc họp ngắn sang mô hình nhẹ hơn và áp hạn mức phút họp tiêu chuẩn theo gói hợp đồng
- KHÔNG THÌ: Không tăng giá đồng loạt cho toàn bộ khách hàng đang ký khiến nhóm khách dùng bình thường bỏ đi

## Luật 4 · O1 ⏹
- NẾU: O1 (% khách chạy thử ký hợp đồng thật) < 35%
- TRONG: 2 tháng liên tiếp
- VÀ: có ít nhất 4 doanh nghiệp hoàn tất giai đoạn chạy thử
- THÌ: Ngừng mở chương trình chạy thử miễn phí không kèm văn bản tiêu chí thành công và chỉ triển khai pilot cho khách có người ký cam kết lịch chốt ngày 21
- KHÔNG THÌ: Không kéo dài thời gian chạy thử thêm 1 tháng hay giảm giá sâu để ép khách ký

## Luật 5 · O2
- NẾU: O2 (% ghế được cấp thật sự dùng trong 14 ngày) < 30%
- TRONG: 4 tuần liên tiếp trên cùng một khách hàng
- VÀ: hợp đồng của khách hàng đó có ít nhất 20 ghế
- THÌ: Gọi trực tiếp cho trưởng phòng phụ trách trong tuần tới để cài luồng gửi biên bản tự động vào lịch họp sẵn có và tổ chức buổi hướng dẫn 30 phút cho nhóm chưa dùng
- KHÔNG THÌ: Không gửi email nhắc nhở hàng loạt để kéo lượt mở ứng dụng ảo không tạo ra biên bản thật

## Guardrail

- Khi đẩy O1 (% khách chạy thử ký thật) lên trên 50% hoặc rút ngắn O3 (chu kỳ bán) xuống dưới 14 tuần, L1 (TTFV) không được vượt 45 ngày và O2 (% ghế thật sự dùng) sau 30 ngày ký không được tụt dưới 40%; nếu vi phạm thì hợp đồng đó không tính là đạt chỉ tiêu bán hàng.
