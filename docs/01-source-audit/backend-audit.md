# Kiểm Toán Backend (Backend Audit)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Danh sách 11 Service trong mã nguồn gốc

| Service | Đường dẫn gốc | Port | Database | Số Entity | Số Controller | Số Test File | Đánh giá MVP |
|---|---|---|---|---|---|---|---|
| `eureka-server` | `eureka-server/` | `8761` | Không | 0 | 0 | 0 | **SIMPLIFY / REMOVE** (nếu dùng static routing) |
| `api-gateway` | `api-gateway/` | `8080` | Không | 0 | 2 | 6 | **KEEP / SIMPLIFY** |
| `auth-service` | `server/auth-service/` | `8081` | `auth_db` | 12 | 7 | 16 | **SIMPLIFY** |
| `movie-service` | `server/movie-service/` | `8082` | `movie_db` | 30 | 34 | 128 | **SIMPLIFY** |
| `booking-service` | `server/booking-service/` | `8083` | `booking_db` | 23 | 14 | 37 | **SIMPLIFY** (tách Food ra) |
| `payment-service` | `server/payment-service/` | `8084` | `payment_db` | 11 | 9 | 23 | **SIMPLIFY** |
| `notification-service` | `server/notification-service/` | `8085` | `notification_db` | 13 | 4 | 15 | **DEFER** |
| `user-service` | `server/user-service/` | `8086` | `user_db` | 15 | 15 | 16 | **SIMPLIFY** (bỏ HR/Payroll) |
| `promotion-service` | `server/promotion-service/` | `8087` | `promotion_db` | 14 | 12 | 19 | **DEFER** |
| `score-service` | `server/score-service/` | `8088` | `score_db` | 10 | 6 | 11 | **DEFER** |
| `analytics-service` | `server/analytics-service/` | `8089` | `analytics_db` | 20 | 3 | 12 | **DEFER / REMOVE** |

## 2. Chi tiết các Service cốt lõi MVP

- **`api-gateway` (`8080`):** Dùng `AuthenticationFilter` kiểm tra JWT, tra cứu Redis (`blacklist:<sha256>`, `revoked_session:<sid>`, `account_revoked_after:<uid>`), chuyển tiếp header `loggedIn*` và `X-Authenticated-*`. Có `RateLimitConfig` và Resilience4j `tmdbImport`.
- **`auth-service` (`8081`):** `AuthController` (`/api/auth`), `SessionController`, `AccountController`, `RoleController`, `PermissionController`, `AccessProfileController`, `AuditController`. Có OAuth2, `CccdCheckClient` (Resilience4j), Kafka outbox. **Lưu ý:** khai báo `mapstruct:1.6.3` nhưng không dùng.
- **`user-service` (`8086`):** Gồm cả hồ sơ khách hàng (`User`, `CustomerProfile`, `Avatar`) lẫn hệ thống HR (`Department`, `Position`, `Employee`, `AttendanceRecord`, `LeaveRequest`, `Payroll`, `WorkShift`). Dùng Cloudinary cho avatar. **Lưu ý:** `DashboardService` có `@Cacheable` nhưng thiếu `@EnableCaching`.
- **`movie-service` (`8082`):** Quản lý `Movie`, `Genre`, `Cinema`, `Auditorium`, `Seat`, `SeatType`, `Showtime`, `PricePolicy`, `ShowtimePrice`, kèm TMDB Sync (`TmdbClient`, MapStruct), Google OR-Tools auto-schedule, Cloudinary. **Lưu ý:** khai báo `spring-kafka` và `lombok` trong `pom.xml` nhưng không sử dụng trong mã nguồn Java.
- **`booking-service` (`8083`):** Quản lý `Booking`, `BookingTicket`, `TicketScanEvent`, `SeatReservation`, **và toàn bộ F&B (`com.lorafilm.booking.food.*`: `FoodCatalogItem`, `FoodOrder`, `FoodOrderItem`)**. Dùng `jjwt:0.12.3` (lệch so với `0.12.6` ở các service khác), Socket.IO (`9093`), Redis lock, Kafka outbox.
- **`payment-service` (`8084`):** Quản lý `Payment`, `CashPaymentDetail`, `CounterCashSession`, `PaymentRefund`, hỗ trợ `MockCallbackController` (`/api/payments/mock`), `VnPayPaymentProvider`, `MomoPaymentProvider`, Kafka outbox.

## 3. Phân tích phiên bản thư viện

- **Java:** `21` (tất cả `pom.xml`)
- **Spring Boot:** `3.3.5` | **Spring Cloud:** `2023.0.4`
- **JJWT:** `0.12.6` (`api-gateway`, `auth`, `user`, `movie`, `payment`, `notification`, `promotion`), `0.12.3` (`booking`), `0.11.5` (`analytics`, `score`)
- **Config:** Toàn bộ dùng `application.example.properties`, không commit `application.properties`.
