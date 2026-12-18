# Ánh Xạ Quan Hệ Dữ Liệu (Relationship Mapping)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Bảng nguồn | Bảng đích | Loại quan hệ | Cơ chế liên kết |
|---|---|---|---|
| `accounts` (`auth_db`) | `users` (`user_db`) | 1 — 1 | Logic qua `account_public_id` |
| `movies` (`movie_db`) | `genres` (`movie_db`) | N — N | Foreign Key qua `movie_genres` |
| `cinemas` (`movie_db`) | `auditoriums` (`movie_db`) | 1 — N | Foreign Key `cinema_id` |
| `auditoriums` (`movie_db`) | `seats` (`movie_db`) | 1 — N | Foreign Key `auditorium_id` |
| `movies` & `auditoriums` | `showtimes` (`movie_db`) | 1 — N | Foreign Key `movie_id`, `auditorium_id` |
| `food_categories` (`food_db`) | `food_items` (`food_db`) | 1 — N | Foreign Key `category_id` |
| `food_combos` (`food_db`) | `food_items` (`food_db`) | N — N | Foreign Key qua `food_combo_items` |
| `bookings` (`booking_db`) | `showtimes` (`movie_db`) | N — 1 | Logic qua `showtime_public_id` |
| `booking_food_items` (`booking_db`) | `food_items` / `food_combos` (`food_db`) | N — 1 | Logic qua `item_public_id` + snapshot |
| `payments` (`payment_db`) | `bookings` (`booking_db`) | 1 — 1 | Logic qua `booking_public_id` |
