# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md).

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai, nên trợ lý bị khóa trong ba lớp. Một: trợ lý chỉ trả lời học phí, lịch khai giảng, ưu đãi từ bảng dữ liệu trung tâm duyệt (phần 4.000 token cache); câu hỏi ngoài bảng, xin giảm giá, khiếu nại, muốn gặp người thì chuyển tư vấn viên, không tự đoán. Hai: mọi con số trợ lý nói (giá, ngày khai giảng) đều kèm câu "giá chính thức theo phiếu đăng ký tại trung tâm", và trợ lý không được hứa giảm giá hay cam kết đầu ra. Ba: chúng tôi đọc lại 5% số cuộc mỗi tháng (khoảng 150 cuộc), cuộc sai được ghi lỗi, sửa dữ liệu trong 48 giờ và báo trong báo cáo tháng. Trên eval hiện tại trợ lý tự xong 70% cuộc, 30% chuyển người. Nếu trợ lý báo sai giá, trung tâm áp dụng giá đúng và chúng tôi không tính tiền cuộc đó; nếu tỷ lệ lỗi tuần vượt ngưỡng trong luật dừng, trợ lý chuyển sang chế độ chỉ chào và hẹn tư vấn viên gọi lại.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu ở đây là tin nhắn Zalo/fanpage, tên và số điện thoại phụ huynh, độ tuổi và trình độ học viên. Không dùng để huấn luyện mô hình: chúng tôi gọi mô hình qua API thương mại với điều khoản nhà cung cấp không dùng dữ liệu API để huấn luyện, và hợp đồng với trung tâm ghi rõ điều này. Dữ liệu của trung tâm nào chỉ dùng cho trung tâm đó, không trộn giữa các trung tâm. Log hội thoại giữ 12 tháng để QA và đối soát hóa đơn, số điện thoại được che khi QA đọc lại. Thành thật: văn bản xử lý dữ liệu cá nhân theo Luật Bảo vệ dữ liệu cá nhân 2025 (hiệu lực từ 01/01/2026) chưa có, deadline ở bảng dưới.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Lịch học thử và thông tin phụ huynh đã được ghi thẳng vào EduManager của trung tâm, nên nằm ở hệ thống trung tâm đang dùng, không phụ thuộc chúng tôi. Tin nhắn gốc vẫn nằm trong Zalo OA và fanpage của trung tâm. Log hội thoại phía chúng tôi trung tâm tải được bất kỳ lúc nào dạng CSV; nếu ngừng hoạt động, chúng tôi cam kết báo trước 60 ngày, gửi bản xuất toàn bộ và xóa dữ liệu sau 30 ngày kèm biên bản. Trợ lý tắt thì tin nhắn quay về hộp thư Zalo OA như trước, trung tâm không mất kênh nào.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Containment 70% trên eval và chạy thử (2.100 / 3.000 cuộc), 30% chuyển người: giảm giá, khiếu nại, muốn gặp người, câu ngoài bảng dữ liệu. Cần thêm: tỷ lệ trả lời sai giá trên bộ eval riêng, bổ sung trong tháng 1 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Hà Anh (founder) viết bảng rủi ro 1 trang: sai giá thì trung tâm áp giá đúng, startup không tính tiền cuộc đó; trung tâm có nút tắt trợ lý. Deadline 31/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Hà Anh viết luật dừng: containment tuần < 57,9% hoặc lỗi sai giá > 2% số cuộc QA thì chuyển chế độ "chào và hẹn gọi lại". Deadline 10/01/2027 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File 3-cost-price.xlsx: chi phí 1.821đ/cuộc hoàn thành, giá 5.500đ, biên lãi gộp 66,9%, ngưỡng sống còn containment 57,9% so với eval 70% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Hà Anh dựng dashboard theo từng trung tâm: containment tuần, số cuộc hoàn thành, lịch học thử, lỗi QA, biên lãi gộp. Deadline 15/01/2027 (trước khi chạy 5 trung tâm tháng 1) |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Phác thảo báo cáo tháng 4 con số ở bảng dưới; bản đầu tiên gửi giám đốc 5 trung tâm thử cuối tháng 1 |

Văn bản xử lý dữ liệu cá nhân (Luật Bảo vệ dữ liệu cá nhân 2025 (hiệu lực từ 01/01/2026)) cho câu hỏi 2: Hà Anh soạn, deadline 15/01/2027.

## Báo cáo tháng gửi người giữ tiền

Gửi giám đốc trung tâm, nói bằng tin nhắn, lịch học thử và tiền.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Tin nhắn ngoài giờ được trả lời trong 1 phút | 1.350 cuộc (45% của 3.000), trước đây chờ đến sáng hôm sau | Đây là phụ huynh trước đây nhắn rồi đi hỏi trung tâm khác |
| Lịch học thử trợ lý đặt được | 180 lịch, kỳ vọng 54 đăng ký (30%) × 6 triệu = 324 triệu học phí | Nối thẳng vào doanh thu, đối chiếu được với số đăng ký thật trong EduManager |
| Tiền trả cho trợ lý so với ca tối | 11,55 triệu so với 18 triệu lương 2 tư vấn viên (64%) | Ngôn ngữ của bảng lương, giám đốc tự kiểm |
| Cuộc tư vấn viên phải nhận lại | 900 cuộc (30%), giảm bao nhiêu so với tháng trước | Cho biết tư vấn viên ca ngày được rảnh bao nhiêu giờ để gọi lại phụ huynh chốt khóa |
