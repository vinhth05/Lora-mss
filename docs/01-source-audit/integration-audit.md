# Kiểm Toán Tích Hợp (Integration Audit)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Phân loại tích hợp: Khai báo vs Thực tế sử dụng

| Công nghệ / Tích hợp | Trạng thái trong mã nguồn gốc | Đánh giá cho MVP |
|---|---|---|
| **Eureka Discovery (`8761`)** | Dùng thực tế tại `api-gateway` (`lb://`) và các service | **SIMPLIFY / REMOVE** (nếu dùng Docker Compose / localhost static URLs) |
| **API Gateway (`8080`)** | Dùng thực tế: routing, JWT filter, Redis revocation, rate limit | **KEEP / SIMPLIFY** (bỏ Redis revocation nếu không dùng Redis) |
| **OpenFeign** | **Không sử dụng** ở bất kỳ service nào | Không dùng trong MVP |
| **RestClient / RestTemplate / HttpClient** | Dùng thực tế cho giao tiếp đồng bộ giữa `booking`, `movie`, `payment`, `user` | **KEEP** (chuẩn hóa dùng `RestClient` của Spring Boot 3.3) |
| **Apache Kafka** | Dùng thực tế tại `auth`, `user`, `booking`, `payment`, `notification`, `promotion`, `score`, `analytics`. **Riêng `movie-service` có khai báo trong `pom.xml` nhưng 0% sử dụng.** | **REMOVE / DEFER** (MVP dùng giao tiếp HTTP đồng bộ) |
| **Redis** | Dùng thực tế tại `api-gateway` (blacklist), `auth` (OTP), `user` (lock), `booking` (lock), `promotion` (lock/cache). `user-service` có `@Cacheable` nhưng thiếu `@EnableCaching`. | **DEFER / REMOVE** (dùng DB lock/transaction cho giữ ghế MVP) |
| **Socket.IO (`9093`)** | Dùng thực tế trong `booking-service` (`netty-socketio`) cho trạng thái ghế realtime | **DEFER** (MVP dùng REST API kiểm tra ghế trống + giữ ghế DB) |
| **Cloudinary** | Dùng tại `user-service`, `movie-service`, `booking-service` | **SIMPLIFY** (cho phép nhập URL ảnh trực tiếp hoặc upload đơn giản) |
| **VNPay / MoMo / Mock** | `payment-service` có cả 3 (`VnPayPaymentProvider`, `MomoPaymentProvider`, `MockCallbackController`) | **SIMPLIFY** (chỉ giữ Mock Payment cho MVP — `PENDING APPROVAL`) |
| **TMDB & OR-Tools & JGit** | TMDB + OR-Tools trong `movie-service`; JGit trong `notification-service` | **DEFER / REMOVE** |
