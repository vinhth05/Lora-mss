# Quy Chuẩn Lập Trình Chung (Coding Standards)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 15 Nguyên tắc bắt buộc của Project Owner

1. Sử dụng `application.properties` cho cấu hình Spring (không dùng `.yml`).
2. **Không sử dụng Lombok** (viết getter/setter, constructor, logger tường minh).
3. **Không sử dụng Flyway** (quản lý schema thủ công qua script/JPA `validate`).
4. Tránh tạo Entity dư thừa.
5. Tránh tạo Service và Interface dư thừa (không cần tạo `FooService` + `FooServiceImpl` nếu chỉ có 1 implementation).
6. Tránh trừu tượng hóa quá mức (over-engineering).
7. Tuân thủ quy ước đặt tên rõ ràng (`PascalCase` cho class, `camelCase` cho biến/hàm, `snake_case` cho cột DB).
8. Giữ Controller mỏng (chỉ nhận request, validate, gọi service, trả response).
9. Sử dụng DTO cho mọi hợp đồng API (không trả Entity trực tiếp ra JSON).
10. Kiểm tra dữ liệu đầu vào (`@Valid`, Bean Validation).
11. Xử lý lỗi nhất quán qua `@RestControllerAdvice` ([api-error-standard.md](../05-api-design/api-error-standard.md)).
12. Sử dụng `@Transactional` ở tầng Service tại những nơi cập nhật dữ liệu quan trọng.
13. Tôn trọng ranh giới nghiệp vụ (`Movie`, `Food`, `Booking` độc lập).
14. Tránh lặp lại logic (tách helper dùng chung khi cần).
15. Viết test cho các quy tắc nghiệp vụ quan trọng.
