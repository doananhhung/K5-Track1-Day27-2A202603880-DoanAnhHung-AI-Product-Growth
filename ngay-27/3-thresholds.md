# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Thời gian tới giá trị đầu tiên (TTFV) | < 30 ngày | 30–60 ngày | > 60 ngày | NGÀNH: Bộ chỉ số B2B deck Day 27 (Slide 37–38) · kiểm tra 14/12/2026 | Khách doanh nghiệp quá 60 ngày chưa thấy kết quả đo được gần như chắc chắn không gia hạn ở kỳ năm sau. |
| L2 | Tỷ lệ hợp đồng rớt khâu duyệt an toàn và mua hàng | < 10% | 10–20% | > 20% | NGÀNH: Bộ chỉ số B2B deck Day 27 (Slide 37) · kiểm tra 14/12/2026 | Rớt quá 20% ở vòng cuối làm lãng phí toàn bộ công demo và chạy thử khiến CAC thực tế đội lên mạnh. |
| L3 | Chi phí AI mỗi ghế đang dùng (quy đổi tháng) | ≤ 22.000đ | 22.001–35.000đ | > 35.000đ | TỰ TÍNH: xem phép tính L3 | Với hợp đồng 40 ghế và tổng đầu vào 47 triệu, mức ≤ 22.000đ mới giữ được hoàn vốn ≤ 12 tháng khi 100% ghế dùng, còn > 35.000đ đẩy hoàn vốn vượt 13,8 tháng. |
| O1 | Tỷ lệ khách chạy thử ký hợp đồng thật | > 50% | 35–50% | < 35% | NGÀNH: ICONIQ khảo sát công ty phần mềm 2026 (deck Day 27 Slide 37) · kiểm tra 14/12/2026 | Trung vị ngành AI B2B năm 2026 đạt khoảng 50% (tăng từ 36% năm 2025), dưới 35% nghĩa là phễu chạy thử đang đốt công kỹ sư mà không ra hợp đồng. |
| O2 | Tỷ lệ ghế được cấp thật sự dùng | > 60% | 30–60% | < 30% | NGÀNH: Bộ chỉ số B2B deck Day 27 (Slide 37) · kiểm tra 14/12/2026 | Dưới 30% nhân viên dùng thật đồng nghĩa hơn 70% ghế mua bị bỏ không nên người ký séc sẽ cắt hợp đồng khi đến kỳ gia hạn. |
| O3 | Chu kỳ bán trung bình | ≤ 14 tuần | 15–19 tuần | > 19 tuần | TỰ TÍNH: xem phép tính O3; NGÀNH: ICONIQ 2026 (deck Day 27 Slide 37) · kiểm tra 14/12/2026 | Runway 9 tháng (~39 tuần) chỉ kịp gần 2,8 vòng bán ở mức 14 tuần và dưới 2 vòng nếu vượt trung vị ngành 19 tuần. |
| G1 | Thời gian hoàn vốn (CAC + triển khai) | ≤ 12 tháng | 12,1–15 tháng | > 15 tháng | TỰ TÍNH: xem phép tính G1 | Mục tiêu công ty ở Khối 1 là hoàn vốn ≤ 12 tháng trong vòng đời hợp đồng năm đầu; vượt 15 tháng sẽ lỗ ròng nếu khách không gia hạn. |

## Phép tính TỰ TÍNH

### L3

Nguồn đầu vào (Khối 1 · Bài B · Harbor Docs):
- Giá bán = 120.000đ/ghế/tháng; khách trung bình = 40 ghế → Doanh thu/khách/tháng = 40 × 120.000 = 4.800.000đ/tháng.
- Tổng chi phí đầu vào mỗi khách = CAC 35.000.000đ + công triển khai 12.000.000đ = 47.000.000đ.
- Để hoàn vốn ≤ 12 tháng (mục tiêu Khối 1), lãi gộp tối thiểu mỗi khách mỗi tháng = 47.000.000 ÷ 12 ≈ 3.916.667đ/tháng.
- Tổng chi phí AI tối đa mỗi khách (khi 100% trong 40 ghế đều dùng) = 4.800.000 − 3.916.667 = 883.333đ/tháng → Chi phí AI tối đa mỗi ghế đang dùng = 883.333 ÷ 40 ≈ 22.083đ/ghế/tháng (chốt ngưỡng Xanh ≤ 22.000đ/ghế/tháng).
- Kiểm tra mốc Đỏ 35.000đ/ghế/tháng (khi 40 ghế dùng): Tổng chi phí AI = 40 × 35.000 = 1.400.000đ → Lãi gộp = 4.800.000 − 1.400.000 = 3.400.000đ/tháng → Thời gian hoàn vốn = 47.000.000 ÷ 3.400.000 ≈ 13,82 tháng (vượt mục tiêu 12 tháng gần 2 tháng và biên lãi gộp tụt xuống 70,8%).

### O3

Nguồn đầu vào (Khối 1 · Bài B · Harbor Docs và ICONIQ 2026 Slide 36–37):
- Tiền còn đủ chạy (runway) = 9 tháng × 4,33 tuần/tháng ≈ 39 tuần.
- Ở mức chu kỳ bán trung bình hiện tại 14 tuần (Khối 1): Số vòng bán tối đa trong runway = 39 ÷ 14 ≈ 2,79 vòng (chốt ngưỡng Xanh ≤ 14 tuần).
- Ở mức trung vị ngành B2B AI 19 tuần (ICONIQ 2026): Số vòng bán tối đa trong runway = 39 ÷ 19 ≈ 2,05 vòng; nếu > 19 tuần thì số vòng bán < 2 vòng, công ty không kịp hoàn tất vòng bán thứ hai trước khi cạn tiền (chốt ngưỡng Đỏ > 19 tuần).

### G1

Nguồn đầu vào (Khối 1 · Bài B · Harbor Docs):
- Tổng chi phí thu hút và triển khai 1 khách = CAC 35.000.000đ + công triển khai 12.000.000đ = 47.000.000đ.
- Lãi gộp mỗi ghế đang dùng = 120.000 − 30.000 = 90.000đ/ghế/tháng.
- Với 40 ghế đều dùng, lãi gộp mỗi khách = 40 × 90.000 = 3.600.000đ/tháng → Thời gian hoàn vốn hiện tại theo Khối 1 = 47.000.000 ÷ 3.600.000 ≈ 13,06 tháng (đang nằm ở vùng Vàng vì vượt mục tiêu ≤ 12 tháng của công ty).
- Ngưỡng Xanh ≤ 12 tháng lấy đúng mục tiêu Khối 1; ngưỡng Đỏ > 15 tháng ứng với mức vượt quá 1,25 lần kỳ hợp đồng năm đầu (tương đương lãi gộp tụt xuống dưới 47.000.000 ÷ 15 ≈ 3.133.333đ/tháng).
