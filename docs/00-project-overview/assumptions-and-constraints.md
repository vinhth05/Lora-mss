# Giả Định Và Ràng Buộc (Assumptions & Constraints)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Giả định (Assumptions)

1. Nhóm có chính xác **5 thành viên**, làm việc trên máy cá nhân hệ điều hành Windows, sử dụng Git và các công cụ AI hỗ trợ (Antigravity App / Codex App).
2. Môi trường phát triển có sẵn **Java 21**, **Maven**, **Node.js**, và **MySQL 8.0** (qua Docker hoặc cài đặt trực tiếp).
3. Không có tài khoản merchant thật của VNPay/MoMo trong môi trường phát triển/demo học thuật, do đó Mock Payment là phương án thực tế nhất (`PENDING APPROVAL`).
4. Thành viên Member 02–05 sẽ được Project Owner điền tên thật trước khi bắt đầu Phase 00.

## 2. Ràng buộc kỹ thuật & quy trình (Constraints)

| Ràng buộc | Mô tả |
|---|---|
| **Ràng buộc 1 — Mã nguồn gốc** | `d:\OJT\New folder\hcm26_cpl_java_05_group3` là READ-ONLY, tuyệt đối không chỉnh sửa. |
| **Ràng buộc 2 — Tách biệt Movie & Food** | Food Service phải là module/service độc lập, không chia sẻ entity/repository với Movie Service hoặc Booking Service. |
| **Ràng buộc 3 — Cấu hình Spring** | Bắt buộc dùng `application.properties` (không dùng `.yml`). |
| **Ràng buộc 4 — Không Lombok & Flyway** | Không sử dụng annotation của Lombok; không dùng Flyway migration tự động. |
| **Ràng buộc 5 — Kiểm soát thiết kế** | Tránh tạo entity, service, interface dư thừa hoặc trừu tượng hóa quá mức. |
| **Ràng buộc 6 — Phase Gate** | Không được phép nhảy cóc phase/milestone khi chưa có phê duyệt từ Project Owner. |
