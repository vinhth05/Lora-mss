# Đặc Tả Payment API (`payment-service`)

**Chủ sở hữu:** Member 04 — `[MEMBER NAME 4]`  
**Ngày cập nhật:** 2026-12-18  
**Trạng thái phương thức:** Mock Payment mặc định cho MVP (`PENDING APPROVAL` — DEC-002)

---

| Method | Endpoint | Quyền | Mô tả |
|---|---|---|---|
| `POST` | `/api/payments/create` | `CUSTOMER` | Khởi tạo giao dịch thanh toán cho `bookingPublicId` (lấy `totalAmount` từ Booking Service) |
| `POST` | `/api/payments/mock/callback` | `CUSTOMER` | Giả lập kết quả thanh toán (`SUCCESS` hoặc `FAILED`), gọi `/internal/bookings/{id}/confirm` |
| `GET` | `/api/payments/booking/{bookingPublicId}` | `CUSTOMER` | Kiểm tra trạng thái thanh toán của đơn đặt vé |
| `GET` | `/api/admin/payments` | `ADMIN` | Xem lịch sử giao dịch thanh toán |
