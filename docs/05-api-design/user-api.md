# Đặc Tả User API (`user-service`)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Method | Endpoint | Quyền | Mô tả |
|---|---|---|---|
| `GET` | `/api/users/profile` | Authenticated | Lấy thông tin hồ sơ cá nhân (`fullName`, `phone`, `email`, `avatarUrl`) |
| `PUT` | `/api/users/profile` | Authenticated | Cập nhật họ tên, số điện thoại, avatar URL |
| `POST` | `/internal/users` | Internal | `auth-service` gọi để khởi tạo profile khi đăng ký thành công |
| `GET` | `/internal/users/{accountPublicId}` | Internal | Tra cứu thông tin cơ bản người dùng theo `accountPublicId` |
