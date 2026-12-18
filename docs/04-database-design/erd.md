# Sơ Đồ Thực Thể Liên Kết (ERD) — LoraFilm MVP

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

```mermaid
erDiagram
    ACCOUNTS ||--o{ ACCOUNT_ROLES : has
    ROLES ||--o{ ACCOUNT_ROLES : assigned
    ACCOUNTS ||--|| USERS : profile

    MOVIES ||--o{ MOVIE_GENRES : has
    GENRES ||--o{ MOVIE_GENRES : belongs
    MOVIES ||--o{ SHOWTIMES : scheduled
    CINEMAS ||--o{ AUDITORIUMS : contains
    AUDITORIUMS ||--o{ SEATS : has
    SEAT_TYPES ||--o{ SEATS : classifies
    AUDITORIUMS ||--o{ SHOWTIMES : hosts
    SHOWTIMES ||--o{ SHOWTIME_PRICES : prices

    FOOD_CATEGORIES ||--o{ FOOD_ITEMS : groups
    FOOD_COMBOS ||--o{ FOOD_COMBO_ITEMS : contains
    FOOD_ITEMS ||--o{ FOOD_COMBO_ITEMS : included_in

    BOOKINGS ||--o{ SEAT_RESERVATIONS : holds
    BOOKINGS ||--o{ BOOKING_TICKETS : issues
    BOOKINGS ||--o{ BOOKING_FOOD_ITEMS : includes
    BOOKING_TICKETS ||--o{ TICKET_SCAN_EVENTS : verified_by
    BOOKINGS ||--o{ PAYMENTS : paid_by
```

> [!NOTE]
> Các đường nối giữa `BOOKINGS` với `SHOWTIMES`, `SEATS`, `FOOD_ITEMS`, `ACCOUNTS` là **liên kết logic qua `public_id` (giao tiếp API)**, không dùng Foreign Key vật lý xuyên database.
