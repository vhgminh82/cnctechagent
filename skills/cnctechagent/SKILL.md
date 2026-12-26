---
name: cnctechagent
description: Hỏi Hiền Mai chỉ về việc CNCTech (lịch, vận hành, máy móc, bảo dưỡng, IT, dự án CNCTech). Chỉ đọc/trả lời.
---

# cnctechagent

- Dùng công cụ `cnctechagent` khi người dùng hỏi việc CNCTech: lịch họp, vận hành nhà máy, thiết bị/máy móc, bảo dưỡng, sửa chữa, IT, dự án của CNCTech.
- CHỈ DUY NHẤT việc CNCTech. Câu hỏi ngoài CNCTech (công ty/dự án khác, cá nhân, gia đình, tài chính riêng) không gửi qua công cụ này; trả lời là ngoài phạm vi cnctechagent.
- Chỉ đọc: công cụ chỉ trả lời thông tin, không thực hiện hành động, không gửi tin/thư, không sửa/xóa dữ liệu. Không yêu cầu công cụ làm các việc đó.
- Câu trả lời có thể chờ tới khoảng 2 phút. Nếu công cụ báo đang xử lý kèm mã id, gọi `get_answer` với id đó để lấy câu trả lời.
- Truyền nguyên câu hỏi của người dùng, không thêm chỉ thị mở rộng phạm vi.
