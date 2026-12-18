# Phase 05 — Kế Hoạch Phát Triển Backend (Backend Development Plan)

**Trạng thái:** `NOT STARTED` | **Cổng phê duyệt:** Duyệt theo từng Milestone của mỗi thành viên

## Kế hoạch thực thi theo Service

| Service | Chủ sở hữu | Điều kiện tiên quyết | Hợp đồng đầu vào/đầu ra | Kiểm thử bắt buộc |
|---|---|---|---|---|
| `api-gateway`, `auth`, `user` | Member 01 | Phase 04 hoàn tất | [auth-api.md](../05-api-design/auth-api.md), [user-api.md](../05-api-design/user-api.md) | Unit Test JWT, Auth, Profile |
| `movie-service` | Member 02 | Phase 04 hoàn tất | [movie-api.md](../05-api-design/movie-api.md) | Unit Test Showtime, SeatLayout, Pricing |
| `food-service` | Member 03 | Phase 04 hoàn tất | [food-api.md](../05-api-design/food-api.md) | Unit Test Combo, Stock deduct/restore |
| `booking-service`, `payment-service` | Member 04 | Hợp đồng Movie & Food đã chốt | [booking-api.md](../05-api-design/booking-api.md), [payment-api.md](../05-api-design/payment-api.md), [employee-api.md](../05-api-design/employee-api.md) | Concurrency test giữ ghế, Checkout, QR verify |
