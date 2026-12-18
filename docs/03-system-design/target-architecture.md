# Kiến Trúc Mục Tiêu (Target Architecture)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18  
**Trạng thái:** `PENDING APPROVAL` (Minh họa theo Phương án B khuyến nghị)

---

```mermaid
flowchart TB
    FE["Frontend (React 19 + Vite 8) :5173"] --> GW["API Gateway :8080"]
    GW --> AUTH["auth-service :8081"]
    GW --> USER["user-service :8086"]
    GW --> MOVIE["movie-service :8082"]
    GW --> FOOD["food-service :8085 (MỚI)"]
    GW --> BOOK["booking-service :8083"]
    GW --> PAY["payment-service :8084"]

    BOOK -->|RestClient| MOVIE
    BOOK -->|RestClient| FOOD
    BOOK -->|RestClient| PAY
    PAY -->|RestClient Callback| BOOK

    AUTH --- DB1[(auth_db)]
    USER --- DB2[(user_db)]
    MOVIE --- DB3[(movie_db)]
    FOOD --- DB4[(food_db)]
    BOOK --- DB5[(booking_db)]
    PAY --- DB6[(payment_db)]
```

## Đặc điểm chính
- **Đơn giản hóa hạ tầng:** Không dùng `eureka-server`, Kafka, Redis, Socket.IO. `api-gateway` định tuyến trực tiếp qua static URL cấu hình trong `application.properties`.
- **Giao tiếp đồng bộ:** Sử dụng Spring `RestClient` với timeout rõ ràng và xử lý lỗi chuẩn.
- **Độc lập dữ liệu:** 6 database tách biệt (hoặc 6 schema logic nếu chọn Phương án A).
