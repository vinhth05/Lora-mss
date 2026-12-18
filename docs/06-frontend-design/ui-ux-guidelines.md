# Hướng Dẫn UI/UX (UI/UX Guidelines)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

1. **Responsive Design:** Hỗ trợ tốt 3 kích thước màn hình: Mobile (`375px`), Tablet (`768px`), Desktop (`1280px+`).
2. **Trạng thái phản hồi:** Mọi nút gọi API phải có trạng thái `disabled` + `loading` để chống bấm đúp (double-submit) đặc biệt ở bước giữ ghế và thanh toán.
3. **Thông báo lỗi thân thiện:** Ánh xạ `errorCode` từ Backend (ví dụ `SEAT_ALREADY_RESERVED`, `OUT_OF_STOCK`, `TICKET_ALREADY_USED`) sang thông báo tiếng Việt rõ ràng cho người dùng.
4. **Tính nhất quán:** Dùng bảng màu Tailwind thống nhất (tối/rạp chiếu phim cho Customer, sáng/gọn gàng cho Admin và Employee).
