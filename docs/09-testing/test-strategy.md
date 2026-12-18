# Chiến Lược Kiểm Thử (Test Strategy) — LoraFilm MVP

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

## 1. Mục tiêu
Đảm bảo các luồng nghiệp vụ cốt lõi của LoraFilm MVP hoạt động chính xác, không đặt trùng ghế, không tính sai tiền vé + F&B, và không cho phép tái sử dụng vé QR.

## 2. Công cụ
- **Backend:** JUnit 5, Mockito, Spring Boot Test (`MockMvc`), H2 hoặc Testcontainers/MySQL local.
- **Frontend:** Vitest + `@testing-library/react`.
- **API & E2E:** Postman/REST Client hoặc Playwright.
