# Đặc Tả Employee API (`booking-service`)

**Chủ sở hữu:** Member 04 — `[MEMBER NAME 4]`  
**Ngày cập nhật:** 2026-12-18

---

| Method | Endpoint | Quyền | Mô tả |
|---|---|---|---|
| `POST` | `/api/employee/tickets/verify` | `EMPLOYEE`, `ADMIN` | Quét hoặc nhập `qrCode` để kiểm tra thông tin vé (chưa đánh dấu đã dùng) |
| `POST` | `/api/employee/tickets/check-in` | `EMPLOYEE`, `ADMIN` | Xác nhận soát vé thành công, chuyển `BookingTicket.status` sang `USED` và lưu `TicketScanEvent` |
| `GET` | `/api/employee/tickets/history` | `EMPLOYEE`, `ADMIN` | Xem lịch sử các vé nhân viên đã quét trong ngày |

> [!IMPORTANT]
> Nếu vé đã có trạng thái `USED`, API `/api/employee/tickets/check-in` bắt buộc trả về HTTP `409 Conflict` với mã lỗi `TICKET_ALREADY_USED` và thời điểm đã quét trước đó.
