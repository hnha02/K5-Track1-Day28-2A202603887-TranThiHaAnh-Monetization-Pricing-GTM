# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md).

## Pain moment

Người đau là giám đốc trung tâm (người ký), lúc họ thấy hậu quả của ca tối không ai trực.

| Phần | Của bạn |
|---|---|
| Mấy giờ | 8h sáng thứ Hai (sau cuối tuần), và 21h–23h các tối trong tuần khi tin nhắn dồn về |
| Khách đang làm gì | Giám đốc mở báo cáo đầu tuần, thấy hàng chục tin nhắn hỏi học phí, lịch khai giảng từ tối thứ Bảy, Chủ nhật chưa ai trả lời; phụ huynh đã nhắn trung tâm khác. Buổi tối thì tư vấn viên đã về, phụ huynh vừa xem quảng cáo và nhắn hỏi trên điện thoại |
| Đang nhìn vào app, kênh nào | Giám đốc: màn hình tổng quan của phần mềm quản lý trung tâm EduManager (học viên, lịch, doanh thu) và hộp thư Zalo OA của trung tâm. Phụ huynh: Zalo trên điện thoại |

## Điểm nhúng

- Sản phẩm nằm ở: Zalo OA và fanpage của trung tâm (nơi phụ huynh nhắn buổi tối), cài và bật từ mục tích hợp trong EduManager (nơi giám đốc nhìn sáng thứ Hai); lịch học thử trợ lý đặt được ghi thẳng vào lịch của EduManager, không phải một website riêng.

## Tiền nuôi kênh

Chép từ tab `channel`.

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 11.550.000đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 444,2 USD | channel, B14 |
| Ngân sách CAC | 92.719.296đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 3,7 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 52,7% | channel, B18 |

Ngân sách CAC = 11.550.000 × 66,9% × 12 tháng = 92.719.296đ.

- Kết luận vùng chết: Doanh thu 444 USD/tháng nằm giữa vùng chết 50–1.000 USD (channel!B24 báo "Trong vùng chết"): quá đắt để giám đốc tự đăng ký thử như app 299.000đ, quá rẻ để nuôi đội bán hàng rộng; trên giấy ngân sách CAC gấp 3,7 lần 25 triệu và hoàn vốn 3,2 tháng (channel!H8), nhưng con số đó giả định khách ở đủ 12 tháng và đòi bỏ trước 500 triệu nếu muốn có 20 trung tâm bằng người đi bán (channel!H9), quá sức một startup chưa có đội sales.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: EduManager có 1.200 trung tâm đang dùng và giám đốc mở nó mỗi sáng (đúng pain moment), biên sau chia 30% vẫn còn 52,7% (lãi gộp 4.261.608đ/tháng/khách, channel!H7) và không phải bỏ trước 25 triệu cho mỗi khách; cái giá là 30% × 11,55 triệu × 12 = 41,58 triệu/khách/năm (channel!H6), đắt hơn 25 triệu của người đi bán, nên tôi sẽ đàm phán 30% chỉ trong 12 tháng đầu của mỗi trung tâm rồi giảm về 15%.
- Tên công ty đối tác: EduManager (tên giả trong đề bài A), phần mềm quản lý trung tâm đang có 1.200 trung tâm khách hàng
- Đối tác được gì ngoài hoa hồng: Một tính năng "trực tin nhắn buổi tối" để bán thêm mà không phải tự xây AI; lịch học thử trợ lý đặt chảy vào EduManager nên dữ liệu và thời gian dùng phần mềm của họ tăng; lý do để trung tâm không bỏ EduManager sang phần mềm khác
- Nếu họ bỏ mình ngày mai, họ mất gì: Mất 3.465.000đ/tháng cho mỗi trung tâm đang dùng (channel!H5, 100 trung tâm là 346,5 triệu/tháng), mất luồng lịch học thử đổ vào hệ thống của họ, và phải tự xây hoặc tìm đối tác AI khác trong khi trung tâm đã quen với trợ lý

## Kế hoạch 90 ngày

Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 5 trung tâm chạy thật, do EduManager giới thiệu; ký thỏa thuận thử 30 ngày với EduManager | Hà Anh (founder) đi gặp từng giám đốc, cùng người phụ trách đối tác của EduManager | Ngồi cùng tư vấn viên đọc lại hội thoại; đo containment thật từng trung tâm (ngưỡng 57,9%), retry thật (giả định 8%), số tin nhắn 18h–23h, số lịch học thử; ghi lại câu hỏi hay bị chuyển người để bổ sung dữ liệu |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | 30 trung tâm trả tiền vào cuối tháng 3 (2,5% của 1.200); tỷ lệ trung tâm được EduManager giới thiệu đồng ý chạy thử ≥ 30% | Hà Anh + 1 người hỗ trợ triển khai; EduManager gửi giới thiệu trong app và email cho khách của họ | Nút bật trợ lý trong EduManager, cài trong 1 ngày; đèn báo sớm (Day 27): containment tuần < 60% thì dừng mở thêm trung tâm (đèn vàng, báo trước khi chạm ngưỡng sống còn 57,9%, mốc kích hoạt luật dừng ở 5-trust.md), trung tâm có dưới 1.000 cuộc/tháng thì xem lại vì doanh thu không đủ che hạ tầng, tỷ lệ trung tâm ngừng sau tháng đầu > 20% thì dừng |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Chỉ mở rộng khi 30 trung tâm có containment trung bình ≥ 65%, biên sau chia ≥ 50%, ≥ 80% còn dùng sau 60 ngày | Hà Anh | Thắng rõ ngách trung tâm tiếng Anh cỡ vừa trên EduManager trước; sau đó mới xét phần mềm quản lý thứ hai, hoặc ngách trung tâm luyện thi, năng khiếu |
