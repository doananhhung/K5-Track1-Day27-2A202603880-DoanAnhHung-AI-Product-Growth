# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn đề bài B (Harbor Docs) và chốt mô hình B2B ở Trạm 1 | Tôi chốt đề và gửi deck Day 27; AI tóm tắt 3 câu hỏi và đối chiếu 6 chỉ số Slide 37 | Tự rà lại đủ 6 chỉ số trong Slide 37 deck Day 27, kiểm tra trạng thái đo được / chưa đo được không giấu phần log sự kiện biên bản thật |
| Chọn bộ 7 chỉ số và viết thẻ đèn Trạm 2 (`2-metrics.csv`) | AI đề xuất bộ 7 chỉ số và gợi ý tùy chọn thêm O4 (giờ kỹ sư triển khai); tôi quyết | Từ chối gợi ý thêm O4 để giữ bảng gọn 7 chỉ số dễ họp tuần; kiểm lại định nghĩa không đếm lượt mở app ảo và sửa lỗi dấu phẩy CSV ở ô chứa số thập phân bằng script `kiem_nop_bai.py` |
| Suy ngược ngưỡng TỰ TÍNH ở Trạm 3 (`3-thresholds.md`) | AI dựng phép tính suy từ Khối 1; tôi tự kiểm từng bước số học | Tự bấm máy tính lại: 40 × 120.000 = 4.800.000đ, đầu vào 35tr + 12tr = 47tr, hoàn vốn 12 tháng cần lãi gộp ≥ 3.916.667đ → AI tối đa 22.083đ/ghế (40 ghế full dùng); đối chiếu ngày kiểm tra benchmark ICONIQ 2026 trên Slide 37 và commit ngưỡng trước khi mở Khối 2 |
| Viết 5 luật xử lý và Guardrail ở Trạm 4 (`4-rules.md`) | AI nháp khung 5 luật theo mẫu Slide 41 và phản biện vế KHÔNG THÌ; tôi duyệt | Kiểm tra đủ 3 luật ngừng (⏹), bỏ các động từ mơ hồ, đảm bảo vế KHÔNG THÌ chặn đúng phản xạ sai B2B (giảm giá, tuyển thêm sales khi tắc triển khai, kéo dài pilot miễn phí) |
| Tô màu Dashboard Trạm 5 bằng Khối 2 và lập 3 cổng 90 ngày | AI hỗ trợ tính số từ Khối 2 và rà điều kiện cổng; tôi chốt quyết định và kiểm màu | Đối chiếu từng màu với bảng ngưỡng đã commit (không sửa ngưỡng sau khi mở Khối 2), giữ nguyên màu XÁM cho L3, O3, G1 vì Khối 2 không có dữ liệu hoá đơn AI/ngày ký/CAC thực tế; xác minh bằng `tom_tat.py` và `kiem_nop_bai.py` |
