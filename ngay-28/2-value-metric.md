# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md).

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Phần "trả lời xong không cần người" đo được chắc: log có cờ chuyển người, eval + chạy thử cho containment 70%. Phần doanh thu (đăng ký khóa) thì không: 180 lịch học thử qua trợ lý, nhưng phụ huynh đăng ký vì buổi học thử, giáo viên, giá, chứ chưa chứng minh được là vì trợ lý |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | 70% cuộc trợ lý tự làm từ đầu đến cuối; 30% (900 cuộc/tháng) phải chuyển tư vấn viên; còn QA đọc lại 5% số cuộc |

## Hai sản phẩm thật để so

Đã mở link và tự đọc trang giá ngày 15/12/2026.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | AI tự trả lời tin nhắn khách, chuyển người khi không xử lý được | Một outcome: khách xác nhận đã giải quyết, hoặc không hỏi thêm sau câu trả lời của Fin, hoặc Fin chạy xong một quy trình; tối đa 1 outcome mỗi hội thoại, không trả tiền nếu Fin không trả lời được | 0,99 USD / outcome | https://www.intercom.com/pricing | 15/12/2026 |
| Zendesk AI agents | AI agent trả lời yêu cầu của khách trong hệ thống hỗ trợ | Một automated resolution: yêu cầu AI giải quyết xong không chuyển người | 1,50 USD (cam kết trước) hoặc 2,00 USD (trả theo dùng) / resolution; gói Suite có kèm 5–10 resolution mỗi agent/tháng | https://www.zendesk.com/pricing/ | 15/12/2026 |

Tham khảo thêm phía rẻ của thị trường Việt Nam: Fchat bán theo gói tháng (Chatbot 299.000đ/tháng, Business 999.000đ/tháng, đã gồm VAT), https://fchat.vn/price, tra 15/12/2026. Đây là cái câu A (túi phần mềm) sẽ bị đem ra so.

## Decision Note (3 câu)

1. Đơn vị chọn: Usage theo job hoàn thành, tức tính tiền mỗi cuộc hội thoại tư vấn trợ lý trả lời xong mà không chuyển tư vấn viên (5.500đ/cuộc, price!B5–B6); cuộc phải chuyển người thì không tính tiền.
2. Attribution và autonomy, bằng chứng: autonomy trung bình (70% containment theo eval và chạy thử, 30% chuyển người) và attribution trung bình (đếm được chắc cuộc nào xong không cần người qua cờ handover trong log, nhưng không chứng minh được đăng ký khóa là nhờ trợ lý), nên ma trận gợi ý usage/hybrid chứ chưa phải outcome theo doanh thu.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: không lệch; đơn vị này nằm giữa usage và outcome, cùng kiểu Intercom (0,99 USD/outcome) và Zendesk (1,50–2,00 USD/resolution) đang bán, và giám đốc trung tâm dễ đối chiếu với lương ca tối; không chọn tính theo lịch học thử hay theo đăng ký vì phụ huynh nói "tôi đăng ký vì giáo viên chứ không phải vì chatbot" là tôi không có bằng chứng để đòi tiền.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid. Rủi ro khách dùng gấp mười lần đã được che vì mỗi job tính tiền đều có lãi (giá 5.500đ gấp 3 lần chi phí 1.821đ); hướng sau 6 tháng có thể thêm phí nền nhỏ để che hạ tầng 1.200.000đ cho trung tâm rất ít tin nhắn.
