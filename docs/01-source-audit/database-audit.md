# Kiểm Toán Cơ Sở Dữ Liệu (Database Audit)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Kiến trúc dữ liệu hiện tại

- **Hệ quản trị:** MySQL 8.0 (`docker-compose.yml` chạy port `3307:3306`).
- **Khởi tạo:** `docker/mysql/init/01-create-service-databases.sh` tạo **9 database rỗng** (`auth_db`, `user_db`, `movie_db`, `booking_db`, `payment_db`, `notification_db`, `promotion_db`, `score_db`, `analytics_db`).
- **Quản lý Schema:** **Không dùng Flyway**. Tất cả service cấu hình `spring.jpa.hibernate.ddl-auto=validate` và `spring.sql.init.mode=never`. Schema thật được lưu tại `docs/database/mysql/*-service-schema.sql`.

## 2. Thống kê bảng dữ liệu theo Service

| Database | Số bảng | Các bảng cốt lõi cho MVP | Các bảng Enterprise có thể bỏ/hoãn |
|---|---|---|---|
| `auth_db` | 16 | `accounts`, `roles`, `account_roles`, `refresh_tokens` | `access_profiles`, `access_profile_permissions`, `oauth_accounts`, `manager_cinema_assignments`, `outbox_messages`, `login_history`, `audit_logs` |
| `user_db` | 15 | `users`, `customer_profiles`, `avatars` | `departments`, `positions`, `employees`, `employment_actions`, `work_shifts`, `attendance_records`, `leave_requests`, `employee_documents`, `payrolls`, `payroll_details`, `outbox_messages` |
| `movie_db` | 30 | `movies`, `genres`, `movie_genres`, `movie_media`, `cinemas`, `auditoriums`, `seat_types`, `seats`, `showtimes`, `showtime_prices` | `tmdb_sync_state`, `people`, `movie_credits`, `production_companies`, `showtime_schedule_previews*`, `showtime_refund_outbox`, `cinema_closure_periods`, `auditorium_maintenance_windows` |
| `booking_db` | 23 | `bookings`, `booking_tickets`, `ticket_scan_events`, `seat_reservations` (**Tách riêng 3 bảng `booking_food_*` sang `food_db`**) | `booking_outbox_events`, `booking_inbox_events`, `booking_dead_letter_events`, `booking_reconciliation_tasks`, `booking_retry_tasks`, `booking_scheduler_locks`, `booking_sequence_numbers`, `booking_idempotency_keys` |
| `payment_db` | 11 | `payments`, `payment_logs`, `booking_payment_guards` | `counter_cash_sessions`, `payment_analytics_snapshots`, `payment_webhook_events`, `payment_reconciliation_cases`, `payment_outbox_events` |
| `notification_db`, `promotion_db`, `score_db`, `analytics_db` | 13 + 14 + 10 + 20 = 57 | Không dùng cho MVP | Toàn bộ 57 bảng (`DEFER`) |

## 3. Nhận xét quan trọng

- Tổng cộng hệ thống gốc có **152 bảng** across 9 databases.
- Cho **LoraFilm MVP**, số bảng tối thiểu cần thiết chỉ vào khoảng **25–30 bảng**, giúp giảm hơn 80% độ phức tạp dữ liệu.
- Bắt buộc tách 3 bảng F&B (`booking_food_catalog_items`, `booking_food_orders`, `booking_food_items` hoặc thiết kế mới chuẩn `food_db`: `food_categories`, `food_items`, `food_combos`, `food_combo_items`) ra khỏi `booking_db`.
