# Thiết Kế Component Dùng Chung (Component Design)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

| Component | Vị trí | Chức năng |
|---|---|---|
| `ProtectedRoute` & `RoleRoute` | `components/common/` | Kiểm tra JWT từ `AuthContext`, điều hướng về `/login` hoặc `/403` |
| `Navbar` & `Footer` | `components/layout/` | Điều hướng theo trạng thái đăng nhập và vai trò (`ADMIN`, `EMPLOYEE`, `CUSTOMER`) |
| `SeatMapGrid` | `features/booking/` | Render lưới ghế theo hàng/cột, phân biệt `STANDARD` / `VIP` / `BOOKED` / `HELD` |
| `FoodItemCard` | `features/booking/` | Hiển thị ảnh, tên, giá, tồn kho còn lại và bộ chọn số lượng |
| `QrTicketCard` | `features/booking/` | Render mã QR và thông tin vé điện tử |
| `DataTable` & `ConfirmModal` | `components/common/` | Dùng chung cho toàn bộ trang quản trị Admin |
