# Tổng Quan API Hệ Thống (API Overview)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Nhóm API | Service sở hữu | Chủ sở hữu | Tài liệu chi tiết |
|---|---|---|---|
| **Auth API** | `auth-service` (`:8081`) | Member 01 | [auth-api.md](auth-api.md) |
| **User API** | `user-service` (`:8086`) | Member 01 | [user-api.md](user-api.md) |
| **Movie API** | `movie-service` (`:8082`) | Member 02 | [movie-api.md](movie-api.md) |
| **Food API** | `food-service` (`:8085`) | Member 03 | [food-api.md](food-api.md) |
| **Booking API** | `booking-service` (`:8083`) | Member 04 | [booking-api.md](booking-api.md) |
| **Payment API** | `payment-service` (`:8084`) | Member 04 | [payment-api.md](payment-api.md) |
| **Employee API** | `booking-service` (`:8083`) | Member 04 | [employee-api.md](employee-api.md) |

Tất cả các API công khai đi qua **API Gateway (`:8080`)**. Xem ma trận phụ thuộc tại [api-integration-matrix.md](api-integration-matrix.md).
