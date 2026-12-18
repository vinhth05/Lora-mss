# Phân Tích Phương Án Kiến Trúc (Architecture Options)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18  
**Trạng thái:** `PENDING APPROVAL` (DEC-001)

---

## 1. Bối cảnh đánh giá

Mã nguồn gốc được tổ chức thành **11 service Java độc lập** (`eureka-server`, `api-gateway`, `auth`, `user`, `movie`, `booking`, `payment`, `notification`, `promotion`, `score`, `analytics`). Cho phiên bản **LoraFilm MVP**, bất kể chọn kiến trúc nào, **Movie Service** và **Food Service** bắt buộc phải tách thành hai ranh giới sở hữu độc lập.

## 2. So sánh hai phương án kiến trúc

| Tiêu chí đánh giá | Phương án A: Simplified Modular Monolith | Phương án B: Simplified Microservices |
|---|---|---|
| **Cấu trúc** | 1 ứng dụng Spring Boot 3.3.5 duy nhất gồm 6 module package độc lập (`auth`, `user`, `movie`, `food`, `booking`, `payment`) | 7 ứng dụng Spring Boot: `api-gateway` + `auth`, `user`, `movie`, `food` (mới), `booking`, `payment` (bỏ `eureka-server`, Kafka, Redis) |
| **Độ phức tạp** | **Thấp** — 1 process, 1 port (`8080`), debug dễ dàng | **Trung bình** — 7 process, 7 port (`8080`–`8086`), cần cấu hình CORS/Gateway |
| **Nỗ lực phát triển (5 người)** | **Thấp** — Không tốn công viết HTTP Client/Internal API giữa các module | **Trung bình** — Cần viết `RestClient` giữa `booking` ↔ `movie`/`food`/`payment` |
| **Chi phí tích hợp** | **Rất thấp** — Gọi qua module interface/service nội bộ | **Trung bình** — Cần đồng bộ DTO, port, timeout và xử lý lỗi HTTP |
| **Sở hữu Database** | Tách schema logic hoặc tiền tố bảng (`mov_*`, `food_*`, `book_*`) trong cùng MySQL | Tách hoàn toàn 6 database vật lý (`auth_db`, `user_db`, `movie_db`, `food_db`, `booking_db`, `payment_db`) |
| **Chi phí triển khai** | **Rất thấp** — 1 file JAR + 1 MySQL + 1 React | **Trung bình** — Chạy 7 service Java (hoặc Docker Compose 7 container) |
| **Chi phí kiểm thử** | **Thấp** — Dễ viết Integration Test toàn luồng trong 1 context | **Trung bình – Cao** — Cần mock HTTP client hoặc chạy đa service khi E2E |
| **Tái sử dụng code gốc** | Cần gom code từ 5 service gốc vào 1 project mới | **Cao** — Tận dụng trực tiếp cấu trúc service từ repo gốc (đơn giản hóa và tách `food-service`) |
| **Rủi ro xung đột Git** | **Trung bình** — 5 người chung 1 repo/project Java (cần chia package chặt) | **Thấp** — Mỗi thành viên sở hữu thư mục service riêng biệt |
| **Phù hợp MVP học thuật** | Rất cao nếu ưu tiên tốc độ & ổn định | **Rất cao nếu môn học (MSS) yêu cầu kiến trúc Microservices** |

## 3. Khuyến nghị sơ bộ

- **Khuyến nghị:** **Phương án B (Simplified Microservices)** nếu học phần **MSS (Microservice / Software Architecture)** yêu cầu tách service độc lập; hoặc **Phương án A (Simplified Modular Monolith)** nếu được phép dùng Monolith để tối đa hóa độ ổn định Demo.
- Quyết định cuối cùng đang ở trạng thái **`PENDING APPROVAL`** tại [architecture-decision-record.md](architecture-decision-record.md).
