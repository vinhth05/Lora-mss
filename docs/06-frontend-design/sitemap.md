# Sơ Đồ Trang (Sitemap) — LoraFilm MVP

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

```mermaid
flowchart TD
    ROOT["/ (Trang chủ)"] --> MOV["/movies (Danh sách phim)"]
    MOV --> MOV_D["/movies/:movieId (Chi tiết phim & Suất chiếu)"]
    MOV_D --> SEAT["/booking/seats/:showtimeId (Chọn ghế)"]
    SEAT --> FOOD["/booking/foods (Chọn đồ ăn & Combo)"]
    FOOD --> CHK["/booking/checkout (Xác nhận & Thanh toán)"]
    CHK --> PAY["/payments/mock/:paymentId (Thanh toán Mock)"]
    PAY --> RES["/bookings/result/:bookingId (Kết quả & Vé QR)"]
    ROOT --> HIST["/bookings/history (Lịch sử đặt vé)"]
    ROOT --> PROF["/profile (Hồ sơ cá nhân)"]

    ROOT --> EMP["/employee/scan (Quét vé QR)"]
    ROOT --> ADM["/admin (Admin Dashboard)"]
    ADM --> ADM_M["/admin/movies & /admin/genres"]
    ADM --> ADM_C["/admin/cinemas & /admin/auditoriums"]
    ADM --> ADM_S["/admin/showtimes"]
    ADM --> ADM_F["/admin/foods (Items & Combos)"]
    ADM --> ADM_B["/admin/bookings"]
```
