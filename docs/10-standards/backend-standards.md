# Quy Chuẩn Backend (Backend Standards)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

- **Ngôn ngữ & Framework:** Java 21, Spring Boot `3.3.5`, Spring Cloud `2023.0.4`, `jjwt` `0.12.6` (thống nhất cho toàn bộ service, khắc phục lệch `0.12.3`/`0.11.5` ở mã nguồn gốc).
- **Cấu trúc Package đề xuất cho mỗi Service:**
  `com.lorafilm.<service>.{config, controller, dto, entity, repository, service, exception, client}`
- **Tiền tệ:** Luôn dùng `BigDecimal` cho giá vé, giá đồ ăn, tổng tiền.
- **Giao tiếp nội bộ:** Dùng `RestClient` của Spring Boot 3.3.5.
