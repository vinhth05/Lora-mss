# Chiến Lược Cơ Sở Dữ Liệu (Database Strategy)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Nguyên tắc cốt lõi

1. **Tách biệt quyền sở hữu:** Mỗi miền nghiệp vụ sở hữu schema/database riêng: `auth_db`, `user_db`, `movie_db`, `food_db`, `booking_db`, `payment_db`.
2. **Không truy cập chéo DB:** `booking-service` tuyệt đối không query trực tiếp vào `movie_db` hay `food_db`.
3. **Không dùng Flyway:** Theo quy chuẩn của Project Owner, không dùng Flyway. Schema được quản lý qua tài liệu đặc tả và script khởi tạo thủ công khi bước vào Phase triển khai.
4. **Public ID:** Mọi bảng nghiệp vụ chính đều có `public_id` (`VARCHAR(36)` UUID, `UNIQUE`) để giao tiếp qua API, tránh lộ khóa chính `id` (`BIGINT AUTO_INCREMENT`).
5. **Snapshot dữ liệu:** `booking_db` lưu bản sao tên và đơn giá của vé (`booking_tickets`) và đồ ăn (`booking_food_items`) tại thời điểm đặt để lịch sử đơn hàng không bị sai lệch khi Admin đổi giá sau này.
