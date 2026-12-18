# Tóm Tắt Kiểm Toán Mã Nguồn Gốc (Audit Summary)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18  
**Nguồn kiểm toán (READ-ONLY):** `d:\OJT\New folder\hcm26_cpl_java_05_group3`

---

## 1. Bức tranh tổng thể

Hệ thống LoraFilm gốc được xây dựng theo kiến trúc Microservices trên nền **Java 21 + Spring Boot 3.3.5 + Spring Cloud 2023.0.4** kết hợp **React 19.2.6 + Vite 8.0.12** và **MySQL 8.0**.

| Thành phần | Số lượng thực tế | Ghi chú quan trọng |
|---|---|---|
| **Backend Services** | 11 ứng dụng Spring Boot | `eureka-server` (8761), `api-gateway` (8080) + 9 business services (`8081`–`8089`) |
| **Database Schemas** | 9 database MySQL (`*_db`) | Khởi tạo qua script trong `docs/database/mysql/`, **không dùng Flyway** |
| **Frontend Modules** | 14 feature modules, 36 `*Service.js` | React Context + local state; 141 test files (140 pass, 1 fail do ngày hệ thống) |
| **Hạ tầng Docker** | 4 container (`mysql`, `redis`, `zookeeper`, `kafka`) | Các Spring Boot service chạy bên ngoài Docker |

## 2. Phát hiện trọng yếu cho MVP

1. **Food Service chưa tách riêng:** Toàn bộ logic F&B (`com.lorafilm.booking.food.*` và 3 bảng `booking_food_*`) đang nằm trong `server/booking-service`. MVP bắt buộc tách thành `food-service` độc lập.
2. **Độ phình enterprise rất lớn:** 4 service (`analytics`, `notification`, `promotion`, `score`) cùng phần HR/Payroll trong `user-service` và Auto-schedule OR-Tools/TMDB sync trong `movie-service` chiếm >50% độ phức tạp nhưng không thuộc luồng cốt lõi MVP.
3. **Tuân thủ quy chuẩn mới:** Mã nguồn gốc đã **không dùng Flyway** và **không dùng Lombok trong code Java** (dù `pom.xml` của `movie`, `analytics`, `score` vẫn khai báo dependency). Tất cả file `.java` dùng **CRLF** và có chú thích tiếng Việt.

## 3. Tài liệu chi tiết

- [backend-audit.md](backend-audit.md)
- [frontend-audit.md](frontend-audit.md)
- [database-audit.md](database-audit.md)
- [integration-audit.md](integration-audit.md)
- [testing-audit.md](testing-audit.md)
- [technical-debt.md](technical-debt.md)
- [reusable-components.md](reusable-components.md)
- [migration-assessment.md](migration-assessment.md)
