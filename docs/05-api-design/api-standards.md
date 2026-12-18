# Chuẩn Thiết Kế API (API Standards)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

1. **Giao thức & Định dạng:** RESTful JSON (`Content-Type: application/json`), UTF-8.
2. **Đặt tên Endpoint:** Dùng danh từ số nhiều, kebab-case (ví dụ: `/api/movies`, `/api/food-items`, `/api/seat-reservations`).
3. **Phân nhóm Prefix:**
   - `/api/auth/**`, `/api/users/**`, `/api/movies/**`, `/api/foods/**`, `/api/bookings/**`, `/api/payments/**`: Public hoặc Customer (cần JWT tùy route).
   - `/api/admin/**`: Yêu cầu vai trò `ADMIN`.
   - `/api/employee/**`: Yêu cầu vai trò `EMPLOYEE` hoặc `ADMIN`.
   - `/internal/**`: Giao tiếp nội bộ giữa các service, chặn ở API Gateway, yêu cầu header `X-Internal-Token`.
4. **Chuẩn Response Thành công (`ApiResponse<T>`):**
   ```json
   {
     "success": true,
     "message": "Success",
     "data": {},
     "timestamp": "2026-12-18T10:00:00Z"
   }
   ```
5. **Quy tắc thay đổi hợp đồng API:** Không thành viên nào được tự ý sửa cấu trúc DTO/Endpoint của service mình nếu đang được service khác hoặc Frontend sử dụng khi chưa thông báo và được Member 01 review.
