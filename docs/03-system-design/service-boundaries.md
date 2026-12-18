# Ranh Giới Dịch Vụ (Service Boundaries)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Dịch vụ / Module | Chủ sở hữu | Dữ liệu sở hữu | Tuyệt đối KHÔNG làm |
|---|---|---|---|
| **Auth Service** | Member 01 | `accounts`, `roles`, `refresh_tokens` | Không lưu hồ sơ chi tiết (tên, SĐT, avatar), không quản lý phim/đặt vé |
| **User Service** | Member 01 | `users` (profile cơ bản) | Không quản lý mật khẩu/JWT, không chứa HR/Payroll |
| **Movie Service** | Member 02 | `movies`, `genres`, `cinemas`, `auditoriums`, `seats`, `showtimes`, `showtime_prices` | **Không chứa đồ ăn/combo**; không lưu trạng thái giữ ghế/đặt vé |
| **Food Service** | Member 03 | `food_categories`, `food_items`, `food_combos`, `food_combo_items` | **Không dùng chung DB/Entity với Movie hoặc Booking** |
| **Booking Service** | Member 04 | `bookings`, `seat_reservations`, `booking_tickets`, `booking_food_snapshots`, `ticket_scan_events` | **Không truy cập trực tiếp `movie_db` hoặc `food_db`**; chỉ gọi qua API |
| **Payment Service** | Member 04 | `payments`, `payment_logs` | Không tự ý đổi trạng thái ghế nếu chưa thông báo Booking Service |
