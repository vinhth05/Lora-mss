# Trách Nhiệm Member 04 — `[MEMBER NAME 4]` (Booking & Payment)

- **Vai trò:** Booking and Payment Developer
- **Dịch vụ sở hữu:** `booking-service`, `payment-service`.
- **Database sở hữu:** `booking_db`, `payment_db`.
- **Phạm vi:** Seat availability, Seat reservation (10p hold), Booking lifecycle, Food items in booking, Total price calculation, Mock Payment, QR Ticket, Booking history APIs, Employee ticket verification APIs.
- **API cung cấp:** [booking-api.md](../../05-api-design/booking-api.md), [payment-api.md](../../05-api-design/payment-api.md), [employee-api.md](../../05-api-design/employee-api.md).
- **Phụ thuộc:** Gọi `movie-service` (`/internal/showtimes/**`) và `food-service` (`/internal/foods/**`) qua HTTP `RestClient`.
