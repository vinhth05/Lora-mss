# Chiến Lược Đánh Chỉ Mục (Index Strategy)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Bảng | Index đề xuất | Mục đích |
|---|---|---|
| Tất cả bảng chính | `UNIQUE INDEX idx_<table>_public_id (public_id)` | Truy vấn nhanh theo `public_id` từ API |
| `accounts` | `UNIQUE INDEX idx_accounts_email (email)` | Đăng nhập nhanh & chống trùng email |
| `showtimes` | `INDEX idx_showtimes_movie_start (movie_id, start_time)` | Lọc suất chiếu theo phim và ngày |
| `seat_reservations` | `INDEX idx_res_showtime_seat_status (showtime_public_id, seat_public_id, status)` | Kiểm tra trùng ghế cực nhanh |
| `bookings` | `INDEX idx_bookings_account_created (account_public_id, created_at)` | Lịch sử đặt vé của khách hàng |
| `booking_tickets` | `UNIQUE INDEX idx_tickets_qr_code (qr_code)` | Nhân viên quét vé QR tức thì |
| `payments` | `UNIQUE INDEX idx_payments_booking (booking_public_id)` | Chống tạo trùng thanh toán cho 1 booking |
