# Tài Nguyên Có Thể Tái Sử Dụng (Reusable Components)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Thành phần gốc | Vị trí tham chiếu | Mức độ tái sử dụng cho MVP | Ghi chú |
|---|---|---|---|
| **JWT Util & Security Filter** | `api-gateway/.../JwtUtil.java`, `auth-service/.../JwtAuthenticationFilter.java` | Cao (Tham khảo & đơn giản hóa) | Bỏ phần kiểm tra Redis blacklist phức tạp nếu không dùng Redis |
| **Movie & Cinema Domain** | `movie-service` (`Movie`, `Genre`, `Cinema`, `Auditorium`, `Seat`, `Showtime`) | Cao | Giữ mô hình cốt lõi, bỏ TMDB sync & OR-Tools |
| **Food Domain** | `booking-service/src/main/java/com/lorafilm/booking/food/` | Trung bình (Tham khảo để tách) | Di chuyển logic sang `food-service` mới, bổ sung quản lý Combo & tồn kho cơ bản |
| **Booking & Ticket Scan** | `booking-service` (`Booking`, `BookingTicket`, `TicketScanEvent`, `SeatReservation`) | Cao | Giữ logic chống trùng ghế và chống quét lại vé đã dùng |
| **Mock Payment Flow** | `payment-service` (`MockCallbackController.java`, `Payment.java`) | Cao | Phù hợp làm luồng thanh toán mặc định cho MVP |
| **Frontend API Client & AuthContext** | `client/src/services/apiClient.js`, `client/src/contexts/AuthContext.jsx`, `client/src/utils/authStorage.js` | Cao | Cơ chế tự động gắn Bearer token và refresh token hoạt động tốt |
| **QR Scanner UI** | `client/src/features/internal-staff/employee/` (`@zxing/browser`) | Cao | Tái sử dụng cho màn hình Employee quét vé QR |
