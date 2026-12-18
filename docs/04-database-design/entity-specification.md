# Đặc Tả Entity Tối Thiểu Cho MVP (Entity Specification)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. `auth_db` (Member 01)
- `accounts`: `id`, `public_id`, `email` (unique), `password_hash`, `status` (`ACTIVE`/`LOCKED`), `created_at`
- `roles`: `id`, `name` (`CUSTOMER`, `EMPLOYEE`, `ADMIN`)
- `account_roles`: `account_id`, `role_id`
- `refresh_tokens`: `id`, `account_id`, `token_hash`, `expires_at`, `revoked`

## 2. `user_db` (Member 01)
- `users`: `id`, `public_id`, `account_public_id` (unique), `full_name`, `phone`, `avatar_url`, `updated_at`

## 3. `movie_db` (Member 02)
- `genres`: `id`, `public_id`, `name`
- `movies`: `id`, `public_id`, `title`, `description`, `duration_minutes`, `release_date`, `poster_url`, `trailer_url`, `status` (`NOW_SHOWING`, `COMING_SOON`, `ENDED`)
- `movie_genres`: `movie_id`, `genre_id`
- `cinemas`: `id`, `public_id`, `name`, `address`, `city`, `status`
- `auditoriums`: `id`, `public_id`, `cinema_id`, `name`, `total_rows`, `total_cols`
- `seat_types`: `id`, `name` (`STANDARD`, `VIP`), `price_surcharge`
- `seats`: `id`, `public_id`, `auditorium_id`, `seat_type_id`, `row_label`, `seat_number`, `seat_code`
- `showtimes`: `id`, `public_id`, `movie_id`, `auditorium_id`, `start_time`, `end_time`, `base_price`, `status`

## 4. `food_db` (Member 03 — Tách mới)
- `food_categories`: `id`, `public_id`, `name`, `type` (`FOOD`, `DRINK`, `COMBO`), `status`
- `food_items`: `id`, `public_id`, `category_id`, `name`, `description`, `price`, `stock_quantity`, `image_url`, `available`
- `food_combos`: `id`, `public_id`, `name`, `description`, `combo_price`, `image_url`, `available`
- `food_combo_items`: `id`, `combo_id`, `food_item_id`, `quantity`

## 5. `booking_db` (Member 04)
- `bookings`: `id`, `public_id`, `booking_code`, `account_public_id`, `showtime_public_id`, `seat_amount`, `food_amount`, `total_amount`, `status` (`PENDING`, `CONFIRMED`, `CANCELLED`, `EXPIRED`), `created_at`
- `seat_reservations`: `id`, `showtime_public_id`, `seat_public_id`, `booking_id`, `status` (`HELD`, `CONFIRMED`, `RELEASED`), `expires_at`
- `booking_tickets`: `id`, `public_id`, `booking_id`, `seat_public_id`, `seat_code`, `ticket_price`, `qr_code` (unique), `status` (`VALID`, `USED`, `CANCELLED`), `used_at`
- `booking_food_items`: `id`, `booking_id`, `item_public_id`, `item_type` (`ITEM`/`COMBO`), `item_name`, `unit_price`, `quantity`, `line_total`
- `ticket_scan_events`: `id`, `ticket_id`, `employee_public_id`, `scan_result`, `scanned_at`

## 6. `payment_db` (Member 04)
- `payments`: `id`, `public_id`, `booking_public_id` (unique), `amount`, `method` (`MOCK`), `status` (`PENDING`, `SUCCESS`, `FAILED`), `transaction_ref`, `paid_at`
