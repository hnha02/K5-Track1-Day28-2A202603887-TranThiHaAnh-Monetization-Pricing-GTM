# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Mọi con số AI đưa ra đã đối chiếu lại bằng công thức trong file Excel (kể cả vùng nháp cột G–H).

Công cụ: Claude Code (Claude Opus 5.5) trong VS Code, dùng để dựng bản nháp, đọc trang giá đối thủ và phản biện theo các prompt mẫu của từng trạm. Số liệu tính bằng công thức Excel, Excel tự tính lại khi lưu.

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Trạm 2 · Tra trang giá sản phẩm thật (Intercom, Zendesk, Fchat, Bizfly) | Intercom Fin 0,99 USD/outcome; Zendesk 1,50 USD (cam kết) / 2,00 USD (trả theo dùng) mỗi automated resolution; Fchat gói Chatbot 299.000đ/tháng; trang Bizfly lỗi 404 và lỗi DNS | Một phần | Giữ Intercom, Zendesk, Fchat vì trang mở được, giá trích đúng nguyên văn ngày 15/12/2026; bỏ Bizfly vì không mở được trang giá, không ghi giá đoán |
| Trạm 2 · Value metric (Attribution × Autonomy) | "Nên tính tiền theo lịch học thử đặt được, vì gần với doanh thu của trung tâm" | Từ chối | Attribution trung bình: không chứng minh được phụ huynh đăng ký vì trợ lý; tranh chấp hoàn tiền sẽ xảy ra. Ghi là hướng sau 6 tháng nếu đo được tỷ lệ học thử → đăng ký qua EduManager |
| Trạm 3 · CFO stress test, mẫu số | "Chia 3.823.392đ cho 3.000 cuộc ra 1.274đ là sai, phải chia 2.100 cuộc hoàn thành = 1.821đ, thấp hơn thực tế 30%" | Chấp nhận | Đúng với cost!B39–B41; giá sàn dùng 1.821đ |
| Trạm 3 · CFO stress test, tính token | "Có cache: ghi cache 4.000 token 1 lần, đọc cache 7 lượt, 1.000 token mới × 8 lượt, đầu ra 2.000 token = 0,0258 USD; tiết kiệm 48,4%" | Chấp nhận | Tự kiểm lại bằng công thức cost!B20, ra đúng 0,0258 USD |
| Trạm 3 · CFO stress test, biến thể HITL | "Nên bán trọn gói (biến thể B), nhận luôn 900 ca chuyển người để thu cao hơn" | Từ chối | Vùng nháp cost!H5–H9: biến thể B làm chi phí lên 4.392đ/cuộc, sàn 13.176đ vượt trần 6.000đ 2,2 lần, không có giá nào vừa sàn vừa trần |
| Trạm 3 · CFO stress test, retry | "Retry thực tế của chatbot Zalo có thể 15–20%, nên tăng" | Từ chối | Không có số đo nào; giữ 8% theo đề bài (chạy thử), ghi là ước tính và đo lại bằng log tháng 1. Kiểm độ nhạy: retry gấp đôi chỉ thêm 161.000đ/tháng, biên vẫn trên 65% |
| Trạm 3 · Ngưỡng sống còn | "Containment tối thiểu = 3.823.392 ÷ (0,4 × 5.500 × 3.000) = 57,9%; ở 50% biên còn 53,7%" | Chấp nhận | Khớp price!B34 và bảng độ nhạy price!G6–H9 |
| Trạm 4 · Chọn kênh | "Sales-led khả thi vì ngân sách CAC gấp 3,7 lần chi phí người đi bán, hoàn vốn 3,2 tháng; partner 30% lấy 41,58 triệu/khách/năm, đắt hơn" | Một phần | Phép tính đúng (channel!B17, H6, H8) nên ghi rõ vào 4-channel.md, nhưng vẫn chọn partner-led vì cần 500 triệu trả trước cho 20 khách bằng người đi bán và giám đốc đang nhìn EduManager đúng lúc đau; thêm điều kiện đàm phán 30% chỉ trong 12 tháng đầu |
| Trạm 5 · Procurement review | "Câu trả lời yếu nhất là dữ liệu cá nhân phụ huynh: chưa có văn bản theo Luật Bảo vệ dữ liệu cá nhân 2025 (hiệu lực từ 01/01/2026)" | Chấp nhận | Đúng là chưa có; ghi thật là "Chưa có" với người làm và deadline 15/01/2027 thay vì viết như đã có |
| Trạm 6 · Đọc One-Pager như nhà đầu tư | "Thêm câu khẳng định trợ lý tăng 20% tỷ lệ đăng ký để trang hấp dẫn hơn" | Từ chối | Không có số liệu nào cho 20%; trang chỉ dùng số truy được về file Excel |
