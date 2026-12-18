# Kế Hoạch Kiểm Thử Tích Hợp (Integration Test Plan)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh & Member 05  
**Ngày cập nhật:** 2026-12-18

---

Kiểm thử theo đúng 11 bước tại [phase-07-integration.md](../08-roadmap-and-phases/phase-07-integration.md):
- Xác minh `auth-service` → `user-service` tạo profile thành công.
- Xác minh `booking-service` → `movie-service` lấy đúng giá vé.
- Xác minh `booking-service` → `food-service` kiểm tra & trừ đúng tồn kho.
- Xác minh `payment-service` → `booking-service` chuyển trạng thái `CONFIRMED` và sinh QR.
