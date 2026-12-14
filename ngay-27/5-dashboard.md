# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). Đã tô màu sau khi commit `3-thresholds.md` (commit `6549904`), bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) theo đúng ngưỡng đã commit.

- Sản phẩm: Harbor Docs
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Thời gian tới giá trị đầu tiên (TTFV) · hiện 41 ngày (trung vị P1–P5; P5=67, P6=46 chưa đạt) · VÀNG

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Thời gian tới giá trị đầu tiên (TTFV) | 41 ngày (trung vị P1–P5: 18, 25, 41, 52, 67; P6 đã 46 ngày chưa đạt) | < 30 ngày / 30–60 ngày / > 60 ngày | NGÀNH | O2, G1 | VÀNG |
| BÁO SỚM | L2 | Tỷ lệ hợp đồng rớt khâu duyệt an toàn và mua hàng | 28,6% (2 ÷ 7 cơ hội tới vòng duyệt an toàn/mua hàng) | < 10% / 10–20% / > 20% | NGÀNH | O1, O3 | ĐỎ |
| BÁO SỚM | L3 | Chi phí AI mỗi ghế đang dùng (quy đổi tháng) | Chưa có hoá đơn API AI tháng đầu trong Khối 2 | ≤ 22.000đ / 22.001–35.000đ / > 35.000đ | TỰ TÍNH | G1 | XÁM |
| VẬN HÀNH | O1 | Tỷ lệ khách chạy thử ký hợp đồng thật | 40% (2 ÷ 5 khách chạy thử xong ký thật: K1, K2) | > 50% / 35–50% / < 35% | NGÀNH | G1 | VÀNG |
| VẬN HÀNH | O2 | Tỷ lệ ghế được cấp thật sự dùng | 44,2% (TB P1–P6: 71%, 64%, 55%, 38%, 22%, 15%) | > 60% / 30–60% / < 30% | NGÀNH | G1 | VÀNG |
| VẬN HÀNH | O3 | Chu kỳ bán trung bình | Chưa có ngày demo → ký thực tế của K1, K2 trong Khối 2 | ≤ 14 tuần / 15–19 tuần / > 19 tuần | TỰ TÍNH, NGÀNH | G1 | XÁM |
| KẾT QUẢ | G1 | Thời gian hoàn vốn (CAC + triển khai) | Chưa có CAC và chi phí AI thực tế tháng đầu trong Khối 2 | ≤ 12 tháng / 12,1–15 tháng / > 15 tháng | TỰ TÍNH | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 60 ngày TRONG 3 khách triển khai gần nhất THÌ dừng nhận hợp đồng triển khai toàn công ty mới 3 tuần và cắt phạm vi chạy thử xuống 1 việc, 1 phòng ban tới khi < 30 ngày KHÔNG THÌ không tuyển thêm nhân viên bán hàng vào phễu đang tắc.
2. ⏹ NẾU L2 > 20% TRONG 1 quý (12 tuần) VÀ có ≥ 5 cơ hội vào vòng duyệt bảo mật/mua hàng THÌ dừng chào bán mới nhóm doanh nghiệp lớn 2 tuần để làm xong bộ hồ sơ bảo mật và bằng chứng tuân thủ KHÔNG THÌ không giảm giá hợp đồng để cứu deal.
3. NẾU L3 > 35.000đ/ghế/tháng TRONG 2 tuần liên tiếp VÀ trên ≥ 3 khách đang hoạt động THÌ cắt gọn prompt, định tuyến cuộc họp ngắn sang mô hình nhẹ và áp hạn mức phút họp theo gói KHÔNG THÌ không tăng giá đồng loạt cho toàn bộ khách hàng đang ký.
4. ⏹ NẾU O1 < 35% TRONG 2 tháng liên tiếp VÀ có ≥ 4 doanh nghiệp hoàn tất pilot THÌ ngừng chạy thử miễn phí không kèm tiêu chí thành công bằng văn bản, chỉ mở pilot khi có lịch chốt ngày 21 KHÔNG THÌ không kéo dài chạy thử thêm 1 tháng hay giảm giá sâu để ép ký.
5. NẾU O2 < 30% TRONG 4 tuần liên tiếp trên 1 khách hàng VÀ hợp đồng có ≥ 20 ghế THÌ gọi trưởng phòng cài luồng gửi biên bản tự động vào lịch họp sẵn có và hướng dẫn 30 phút KHÔNG THÌ không gửi email nhắc nhở hàng loạt kéo lượt mở app ảo.

- GUARDRAIL: Khi đẩy O1 lên > 50% hoặc rút ngắn O3 xuống ≤ 14 tuần, L1 (TTFV) không được vượt 45 ngày và O2 (% ghế thật sự dùng) sau 30 ngày ký không được tụt dưới 40%; nếu vi phạm thì hợp đồng đó không tính là đạt chỉ tiêu bán hàng.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2 ⏹, vì L2 đang ĐỎ ở mức 28,6% (2 ÷ 7 cơ hội vượt ngưỡng > 20%) và đã đủ cỡ mẫu ≥ 5 cơ hội ngay trong tháng đầu (cần theo dõi hết khung thời gian để chính thức kích hoạt; L1 đang VÀNG 41 ngày và mới 1/3 khách gần nhất > 60 ngày nên Luật 1 chưa chạy).

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L2 (% cơ hội rớt khâu duyệt an toàn và mua hàng) | ≤ 15% trên ≥ 5 cơ hội mới sau khi hoàn thiện hồ sơ bảo mật | Bộ hồ sơ bảo mật & phân quyền PDF kèm báo cáo CRM Closed-Lost ngày 30 | FIX: dừng bán mới thêm 2 tuần, phỏng vấn 3 trưởng phòng IT đã từ chối để bổ sung yêu cầu bảo mật còn thiếu |
| Ngày 60 | L1 (Thời gian tới giá trị đầu tiên — TTFV) | < 30 ngày trên ít nhất 3 khách chạy thử mới liên tiếp | File CSV log hệ thống đạt mốc 10 biên bản họp thật và email xác nhận giá trị của người ký | PIVOT: chuyển từ triển khai toàn công ty sang gói cài đặt hẹp 1 phòng ban chuẩn hoá và tách phí triển khai riêng |
| Ngày 90 | O1 (% khách chạy thử ký hợp đồng thật) | > 50% (tối thiểu 4/8 khách hoàn tất pilot ký hợp đồng năm) | Bản scan hợp đồng năm đã ký và báo cáo chuyển đổi Pilot → Closed-Won trên CRM | KILL: dừng mở rộng Harbor Docs phiên bản doanh nghiệp hiện tại để bảo toàn phần runway còn lại |

- KILL CRITERIA: Nếu tới ngày 14/03/2027 (Ngày 90), tỷ lệ khách chạy thử ký hợp đồng thật (O1) vẫn dưới 35% trên tối thiểu 6 khách hoàn tất pilot hoặc TTFV trung vị (L1) vẫn trên 60 ngày thì dừng hẳn dự án Harbor Docs B2B.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L3 · Chi phí AI mỗi ghế đang dùng (quy đổi tháng) | Nối hoá đơn API STT/LLM theo từng tenant với bảng số ghế tạo ≥ 1 biên bản thật mỗi tuần | 28/12/2026 |
| O3 · Chu kỳ bán trung bình | Bắt buộc nhập ngày demo đầu tiên và ngày ký hợp đồng trên CRM cho K1, K2 và các deal mới | 21/12/2026 |
| G1 · Thời gian hoàn vốn (CAC + triển khai) | Tổng hợp chi phí bán hàng (CAC), giờ kỹ sư triển khai thực tế và hoá đơn AI sau trọn 1 quý của K1, K2 | 14/03/2027 |
