# Ma Trận Tích Hợp API (API Integration Matrix)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Service gọi (Caller) | Service nhận (Callee) | Endpoint | Mục đích |
|---|---|---|---|
| `auth-service` | `user-service` | `POST /internal/users` | Tạo hồ sơ người dùng khi đăng ký |
| `booking-service` | `movie-service` | `GET /internal/showtimes/{id}` | Lấy thông tin suất chiếu, phim, rạp |
| `booking-service` | `movie-service` | `POST /internal/showtimes/{id}/calculate-seats` | Tính giá ghế chuẩn |
| `booking-service` | `food-service` | `POST /internal/foods/validate-and-calculate` | Kiểm tra tồn kho & tính giá F&B |
| `booking-service` | `food-service` | `POST /internal/foods/deduct-stock` | Trừ tồn kho sau khi thanh toán |
| `payment-service` | `booking-service` | `GET /internal/bookings/{id}` | Lấy số tiền cần thanh toán |
| `payment-service` | `booking-service` | `POST /internal/bookings/{id}/confirm` | Xác nhận đơn & sinh vé QR |
| `frontend` | `api-gateway` | `/api/**` | Toàn bộ luồng Customer, Admin, Employee |
