# Đặc Tả Auth API (`auth-service`)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Method | Endpoint | Quyền | Mô tả |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Đăng ký tài khoản `CUSTOMER` (tạo account + gọi User Service tạo profile) |
| `POST` | `/api/auth/login` | Public | Đăng nhập bằng email/password, trả về `accessToken`, `refreshToken`, `role` |
| `POST` | `/api/auth/refresh-token` | Public | Cấp mới `accessToken` từ `refreshToken` hợp lệ |
| `POST` | `/api/auth/logout` | Authenticated | Thu hồi `refreshToken` hiện tại |
| `GET` | `/api/auth/me` | Authenticated | Lấy thông tin tài khoản & vai trò hiện tại từ JWT |
| `POST` | `/api/admin/accounts/staff` | `ADMIN` | Tạo tài khoản nội bộ cho `EMPLOYEE` |
