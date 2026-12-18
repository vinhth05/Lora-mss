# Hành Trình Quản Trị Viên (Admin Journey)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

```mermaid
flowchart TD
    A[Đăng nhập ADMIN] --> B[Admin Dashboard]
    B --> C[Quản lý Phim & Thể loại]
    B --> D[Quản lý Rạp, Phòng & Sơ đồ ghế]
    B --> E[Quản lý Suất chiếu & Giá vé]
    B --> F[Quản lý Đồ ăn, Đồ uống & Combo]
    B --> G[Xem Danh sách Đơn đặt vé]
```

## Quy trình thiết lập dữ liệu mẫu chuẩn
1. Admin tạo Thể loại (`Genres`) → Tạo Phim (`Movies`).
2. Admin tạo Rạp (`Cinemas`) → Tạo Phòng chiếu (`Auditoriums`) → Sinh Sơ đồ ghế (`Seats`).
3. Admin tạo Suất chiếu (`Showtimes`) gắn Phim + Phòng chiếu + Giá vé cơ bản.
4. Admin tạo Danh mục F&B → Sản phẩm → Combo.
5. Admin theo dõi các đơn đặt vé phát sinh tại màn hình quản lý Booking.
