# Quy Chuẩn Cơ Sở Dữ Liệu (Database Standards)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

- **Hệ quản trị:** MySQL 8.0, Charset `utf8mb4`, Collation `utf8mb4_unicode_ci`.
- **Đặt tên bảng & cột:** `snake_case`, tên bảng số nhiều (`movies`, `food_items`, `bookings`).
- **Khóa chính & Public ID:** Dùng `id BIGINT AUTO_INCREMENT PRIMARY KEY` cho nội bộ và `public_id VARCHAR(36) NOT NULL UNIQUE` cho API.
- **Schema Management:** Không dùng Flyway; `spring.jpa.hibernate.ddl-auto=validate` (hoặc `update` chỉ trong giai đoạn dev cục bộ nếu được Vinh cho phép, sau đó chốt về `validate` + SQL init script).
