# Yêu Cầu Phi Chức Năng (Non-Functional Requirements)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Mã | Nhóm | Yêu cầu cụ thể cho MVP |
|---|---|---|
| **NFR-01** | Bảo mật | Mật khẩu băm bằng BCrypt; API bảo vệ bằng JWT Bearer token và kiểm tra vai trò (`CUSTOMER`, `EMPLOYEE`, `ADMIN`). |
| **NFR-02** | Tính toàn vẹn dữ liệu | Không bao giờ cho phép 2 khách hàng đặt thành công cùng 1 ghế trên cùng 1 suất chiếu (dùng Transaction + Unique/Lock DB). |
| **NFR-03** | Khả năng bảo trì | Tách biệt rõ Movie Service và Food Service; không dùng Lombok, không dùng Flyway, cấu hình qua `application.properties`. |
| **NFR-04** | Hiệu năng cơ bản | Thời gian phản hồi các API danh sách/chi tiết < 500ms trong môi trường local với dữ liệu mẫu. |
| **NFR-05** | Giao diện | Hỗ trợ Responsive tốt trên cả Desktop và Mobile (đặc biệt trang chọn ghế và trang Employee quét QR). |
| **NFR-06** | Khả năng kiểm thử | Các luồng nghiệp vụ quan trọng phải có Unit Test / Integration Test và kịch bản kiểm thử E2E rõ ràng. |
