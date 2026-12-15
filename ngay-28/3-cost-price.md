# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`, in bằng `py scripts/tom_tat.py`. Một khách = một trung tâm cỡ vừa, một tháng.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821đ / cuộc hoàn thành | cost, B40 |
| Giá sàn (3 ×) | 5.462đ / cuộc | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000đ / cuộc (12.600.000đ/tháng, theo nhân công) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.500đ / cuộc hoàn thành | price, B6 |
| Biên lãi gộp | 66,9% | price, B21 |
| Ngưỡng sống còn | 57,9% | price, B34 |
| Eval hiện tại | 70% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392đ | cost, B38 |
| Chi phí mỗi job thử | 1.274đ | cost, B39 |

Bốn lớp một tháng: API 2.012.400đ (tính trên 3.000 cuộc thử, vì cuộc hỏng vẫn tốn tiền mô hình) · retry 8% = 160.992đ · hạ tầng 1.200.000đ · HITL (QA đọc lại 5% × 3 phút × 60.000đ/giờ) 450.000đ. Chia cho 3.000 cuộc thử ra 1.274đ, thấp hơn thực tế 30% (cost!B41); con số đúng là chia cho 2.100 cuộc hoàn thành.

Phép tính token (cost!B19–B20): không cache = (8 × 5.000 × 1 + 8 × 250 × 5) ÷ 1 triệu = 0,05 USD. Có cache = ghi cache 4.000 × 1,25 + đọc cache 7 × 4.000 × 0,1 + token mới 8 × 1.000 × 1 + đầu ra 8 × 250 × 5, tất cả ÷ 1 triệu = 0,0258 USD.

## Biến thể HITL

- Chọn: A
- Lý do (một câu): 900 ca chuyển người mỗi tháng do tư vấn viên ca ngày của trung tâm xử lý vì đó là ca chốt học phí, giảm giá, gặp phụ huynh mà chỉ người của trung tâm làm được, nên chỉ QA nội bộ 450.000đ nằm trong chi phí của tôi; nếu nhận về (biến thể B) chi phí tăng thêm 5.400.000đ/tháng (cost!B36), chi phí mỗi job lên 4.392đ, giá sàn 13.176đ vượt trần 6.000đ 2,2 lần (vùng nháp cost!H5–H9), tức biến thể B không bán được ở mức trần này.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công ra 9,0–12,6 triệu/tháng (50–70% của 18 triệu lương 2 tư vấn viên), theo giá trị ra 32,4–81 triệu/tháng (10–25% của 324 triệu học phí từ 180 lịch học thử × 30% × 6 triệu), chênh 6,4 lần (price!H12); tôi chọn theo nhân công vì giám đốc tự kiểm được bằng bảng lương của chính họ, còn con số 324 triệu dựa trên giả định đăng ký là nhờ trợ lý, điều tôi chưa chứng minh được (attribution trung bình, Trạm 2).

Giá bán 5.500đ nằm trong hành lang 5.462–6.000đ. Một tháng trung tâm trả 5.500 × 2.100 = 11.550.000đ, bằng 64% lương ca tối (price!H11). Hành lang hẹp (chỉ 9%) là cảnh báo: giá không có chỗ giảm, muốn giảm phải hạ chi phí (ví dụ hạ tầng 1,2 triệu đang chiếm 31% tổng).

## Ngưỡng sống còn

- Một câu: Ở giá 5.500đ và biến thể A, containment phải ≥ 57,9% để biên lãi gộp còn 60% (price!B34 = 3.823.392 ÷ (40% × 5.500 × 3.000)); eval hiện tại 70%, dư 12,1 điểm; nếu containment tụt về 60% thì biên còn 61,4%, về 50% thì còn 53,7% (vùng nháp price!G6–H9), lúc đó cách sửa đầu tiên là tăng containment (bổ sung câu hỏi hay bị chuyển vào bảng dữ liệu), không phải tăng giá vì giá đã sát trần 6.000đ.

Lưu ý cách tính: ở biến thể A, chi phí tháng không đổi theo containment (lớp API và QA tính trên job thử), còn doanh thu = giá × 3.000 × containment, nên biên = 1 − chi phí ÷ (giá × job thử × containment).
