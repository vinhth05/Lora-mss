# Đặc Tả Movie API (`movie-service`)

**Chủ sở hữu:** Member 02 — `[MEMBER NAME 2]`  
**Ngày cập nhật:** 2026-12-18

---

## 1. Public / Customer APIs
| Method | Endpoint | Mô tả |
|---|---|---|
| `GET` | `/api/movies` | Danh sách phim (hỗ trợ lọc `status`, `genreId`, `keyword`, phân trang) |
| `GET` | `/api/movies/{publicId}` | Chi tiết phim (kèm danh sách thể loại, poster, trailer) |
| `GET` | `/api/genres` | Danh sách thể loại phim |
| `GET` | `/api/cinemas` | Danh sách rạp chiếu phim |
| `GET` | `/api/showtimes` | Lịch chiếu theo `movieId`, `cinemaId`, `date` |
| `GET` | `/api/auditoriums/{publicId}/seat-layout` | Sơ đồ ghế của phòng chiếu |

## 2. Admin APIs (`ADMIN`)
| Method | Endpoint | Mô tả |
|---|---|---|
| `POST/PUT/DELETE` | `/api/admin/movies/**` | CRUD phim |
| `POST/PUT/DELETE` | `/api/admin/genres/**` | CRUD thể loại |
| `POST/PUT/DELETE` | `/api/admin/cinemas/**` | CRUD rạp |
| `POST/PUT/DELETE` | `/api/admin/auditoriums/**` | CRUD phòng chiếu & sinh sơ đồ ghế |
| `POST/PUT/DELETE` | `/api/admin/showtimes/**` | CRUD suất chiếu & giá vé cơ bản |

## 3. Internal APIs (Cho `booking-service`)
| Method | Endpoint | Mô tả |
|---|---|---|
| `GET` | `/internal/showtimes/{publicId}` | Lấy thông tin suất chiếu, phim, rạp, phòng và `basePrice` |
| `POST` | `/internal/showtimes/{publicId}/calculate-seats` | Tính giá chi tiết danh sách `seatPublicIds` (gồm phụ thu `VIP`) |
