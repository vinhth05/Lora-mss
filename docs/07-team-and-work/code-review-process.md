# Quy Trình Code Review (Code Review Process)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

1. **Tạo Pull Request (PR):** Thành viên hoàn thành Milestone → chạy toàn bộ Unit Test tại local → tạo PR vào `develop`.
2. **Người Review:** **Member 01 (Trần Hiển Vinh)** review tất cả PR của Backend và Frontend trước khi merge.
3. **Checklist Review bắt buộc:**
   - Không có Lombok (`@Data`, `@Builder`, v.v.).
   - Không có Flyway.
   - Cấu hình nằm trong `application.properties`.
   - Controller mỏng, dùng DTO, có `@Valid`.
   - Không vi phạm ranh giới giữa `Movie`, `Food` và `Booking`.
   - Có Unit Test cho logic nghiệp vụ mới.
4. **Quy tắc hợp đồng API:** Bất kỳ PR nào làm thay đổi Request/Response DTO đã chốt ở Phase 03 phải được Member 01 và các thành viên bị ảnh hưởng đồng ý trước khi merge.
