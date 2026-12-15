# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Bài A · Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh (tình huống giả định).

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI cho trung tâm tiếng Anh, kết nối Zalo OA và fanpage, tự trả lời tin nhắn | Phần mềm | Quản lý vận hành / người phụ trách marketing, với mức ngân sách phần mềm vài trăm nghìn đến 1 triệu một tháng | Chatbot kịch bản giá rẻ kiểu Fchat (299.000đ/tháng gói Chatbot), phần mềm quản lý trung tâm đang dùng |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần: trả lời học phí, lịch khai giảng, đặt lịch kiểm tra trình độ và học thử trên Zalo OA, fanpage từ 18h đến 23h | Nhân sự | Giám đốc / chủ trung tâm (người ký bảng lương ca tối) | 2 tư vấn viên ca tối và cuối tuần, 18.000.000đ/tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Câu B rơi vào túi nhân sự, nơi trung tâm đang chi sẵn 18 triệu/tháng cho 2 tư vấn viên ca tối, nên giám đốc so tôi với bảng lương đó (giá 11,55 triệu/tháng = 64% bảng lương) chứ không so với chatbot 299.000đ của túi phần mềm; người ký là giám đốc, người đã thấy chi phí và tin nhắn bị bỏ lỡ mỗi sáng thứ Hai.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn buổi tối và cuối tuần: học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử. 45% trong 3.000 cuộc/tháng (khoảng 1.350 cuộc) rơi vào 18h–23h và cuối tuần |
| 2. Hôm nay ai làm | 2 tư vấn viên trực ca tối và cuối tuần; khi họ nghỉ, tin nhắn nằm chờ đến sáng hôm sau |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 2 × 9.000.000đ = 18.000.000đ/tháng tiền lương (price!B10). Thêm phần khách mất: mỗi lịch học thử đáng 30% × 6.000.000đ = 1.800.000đ học phí kỳ vọng; tin nhắn trả lời chậm thì phụ huynh nhắn trung tâm khác |
| 4. Ai duyệt khoản đó | Giám đốc / chủ trung tâm (trung tâm cỡ vừa thường không có trưởng phòng nhân sự riêng); trưởng nhóm tư vấn là người đề xuất và dùng hằng ngày |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, ưu đãi đang niêm yết, lịch khai giảng | Sản phẩm nhận | Dữ liệu lấy từ bảng học phí, lịch học trung tâm cập nhật (phần cache 4.000 token) |
| Hỏi trình độ, độ tuổi, mục tiêu để gợi ý khóa | Sản phẩm nhận | Chỉ gợi ý theo bảng khóa học, không cam kết đầu ra |
| Đặt lịch kiểm tra trình độ, lịch học thử | Sản phẩm nhận | 180 lịch/tháng qua trợ lý (đề bài A) |
| Thương lượng giảm giá ngoài niêm yết, trả góp | Vẫn để người | Chuyển tư vấn viên, trợ lý không được hứa giá |
| Phụ huynh muốn gặp/gọi người, khiếu nại, ca nhạy cảm (học viên đặc biệt) | Vẫn để người | Thuộc 30% ca chuyển người (900 cuộc/tháng) |
| Chốt đăng ký, thu học phí, gọi lại sau buổi học thử | Vẫn để người | Việc tạo doanh thu chính vẫn ở tư vấn viên ca ngày |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn hoàn thành, tức cuộc hội thoại mà trợ lý trả lời đến tin nhắn cuối và trong 24 giờ sau đó không bị chuyển cho tư vấn viên, không có yêu cầu "gặp người".

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có: đó là một phụ huynh được trả lời xong mà tư vấn viên không phải đụng vào, đúng phần việc trung tâm đang trả lương ca tối. Một cuộc gồm 8 lượt gọi mô hình, khách không trả theo lượt |
| Đếm tự động được không? Đếm bằng gì? | Được: log hội thoại có cờ `handover` (chuyển người) và nút "gặp tư vấn viên"; job hoàn thành = cuộc đóng sau 24 giờ không có cờ đó. Dashboard đếm mỗi ngày |
| Viết thành câu chặt được không? | Được: "Sau câu trả lời cuối của trợ lý, trong 24 giờ không có chuyển người và phụ huynh không yêu cầu gặp người". Tính tối đa 1 job mỗi cuộc hội thoại, giống quy tắc của Intercom Fin |
