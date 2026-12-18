# Kế Hoạch Triển Khai (Deployment Plan)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Môi trường phát triển & Demo Local

| Thành phần | Công nghệ | Port mặc định | Ghi chú |
|---|---|---|---|
| **MySQL 8.0** | Docker Container hoặc Local MySQL | `3307` (hoặc `3306`) | Chạy 6 database cho MVP |
| **API Gateway** | Spring Boot 3.3.5 | `8080` | Định tuyến tất cả `/api/**` |
| **Auth Service** | Spring Boot 3.3.5 | `8081` | Kết nối `auth_db` |
| **Movie Service** | Spring Boot 3.3.5 | `8082` | Kết nối `movie_db` |
| **Booking Service** | Spring Boot 3.3.5 | `8083` | Kết nối `booking_db` |
| **Payment Service** | Spring Boot 3.3.5 | `8084` | Kết nối `payment_db` |
| **Food Service** | Spring Boot 3.3.5 | `8085` | Kết nối `food_db` (mới tách) |
| **User Service** | Spring Boot 3.3.5 | `8086` | Kết nối `user_db` |
| **Frontend** | React 19 + Vite 8 | `5173` | Proxy `/api` sang `localhost:8080` |

> [!NOTE]
> Nếu Project Owner phê duyệt **Phương án A (Modular Monolith)**, toàn bộ 6 module backend sẽ chạy chung trên **1 port `8080`**, giảm mạnh tài nguyên RAM khi demo trên máy cá nhân.
