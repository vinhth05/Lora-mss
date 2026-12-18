# Kế Hoạch Kiểm Thử API (API Test Plan)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]` (Phối hợp M01–M04)  
**Ngày cập nhật:** 2026-12-18

---

Mỗi service phải có bộ test `MockMvc` hoặc Postman collection kiểm tra tối thiểu:
1. Happy path cho mọi endpoint Public, Customer, Admin, Employee.
2. Validation error (`400`) khi thiếu trường bắt buộc hoặc giá/số lượng âm.
3. Unauthorized (`401`) khi thiếu token, Forbidden (`403`) khi sai vai trò.
4. Conflict (`409`) cho trùng ghế, hết hàng F&B, vé đã sử dụng.
