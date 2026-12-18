# Ma Trận Phụ Thuộc (Dependency Matrix)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Thành phần phụ thuộc | Phụ thuộc vào | Loại phụ thuộc | Cách giải quyết khi phát triển song song |
|---|---|---|---|
| **Mọi thành viên (M02–M05)** | **M01** (API Standards, Gateway, JWT) | Kỹ thuật & Hợp đồng | M01 chốt chuẩn ở Phase 03–04 trước khi vào Phase 05 |
| **M04 (Booking)** | **M02** (`/internal/showtimes/**`) | Internal REST API | M04 dùng Mock/Stub HTTP theo đúng DTO Phase 03 trong lúc M02 đang code |
| **M04 (Booking)** | **M03** (`/internal/foods/**`) | Internal REST API | M04 dùng Mock/Stub HTTP theo đúng DTO Phase 03 trong lúc M03 đang code |
| **M05 (Frontend)** | **M01–M04** (Public/Customer/Admin/Employee APIs) | REST API | M05 dựng UI trước với mock JSON từ hợp đồng Phase 03, sau đó nối API thật ở Phase 07 |
