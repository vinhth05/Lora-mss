# Quyết Định Kiến Trúc (Architecture Decision Record — ADR)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## ADR-001: Lựa chọn Kiến trúc Tổng thể LoraFilm MVP
- **Trạng thái:** **`PENDING APPROVAL`**
- **Bối cảnh:** Mã nguồn gốc có 11 microservices kèm Eureka, Kafka, Redis, Socket.IO. Đội ngũ MVP chỉ có 5 thành viên.
- **Phương án đề xuất:** **Phương án B — Simplified Microservices** (7 services: `api-gateway`, `auth-service`, `user-service`, `movie-service`, `food-service`, `booking-service`, `payment-service`), bỏ `eureka-server` (dùng static URI trong `api-gateway`), bỏ Kafka/Redis/Socket.IO, thay bằng HTTP `RestClient` đồng bộ.
- **Phương án thay thế:** **Phương án A — Simplified Modular Monolith** (6 module trong 1 Spring Boot app).
- **Hệ quả:** Dù chọn A hay B, toàn bộ quy chuẩn API, hợp đồng DTO và ranh giới DB giữa `Movie` và `Food` trong bộ tài liệu này vẫn giữ nguyên tính độc lập.

## ADR-002: Tách biệt hoàn toàn Movie Service và Food Service
- **Trạng thái:** **APPROVED (Theo yêu cầu bắt buộc của Project Owner)**
- **Quyết định:** Logic F&B (`com.lorafilm.booking.food.*` trong mã nguồn gốc) được tách thành `food-service` độc lập (do Member 03 sở hữu). `movie-service` và `food-service` không chia sẻ entity, repository hay database. `booking-service` chỉ gọi REST API của `movie-service` và `food-service`.

## ADR-003: Loại bỏ Lombok, Flyway và chuyển cấu hình sang `application.properties`
- **Trạng thái:** **APPROVED (Theo ràng buộc của Project Owner)**
- **Quyết định:** Không dùng Lombok (`@Data`, `@Builder`, v.v.), không dùng Flyway, mọi cấu hình dùng `application.properties`.
