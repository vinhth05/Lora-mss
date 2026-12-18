# Phân Quyền Người Dùng (User Roles) — LoraFilm MVP

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

Trong mã nguồn gốc tồn tại 4 nhóm vai trò (`CUSTOMER`, `EMPLOYEE`, `MANAGER`, `ADMIN`) cùng hệ thống `AccessProfile` và hàng chục `Permission` chi tiết. Cho phiên bản **MVP**, hệ thống được đơn giản hóa còn **3 vai trò cố định**:

| Vai trò | Mô tả | Quyền hạn chính |
|---|---|---|
| **CUSTOMER** | Khách hàng đặt vé | Xem phim/rạp/suất chiếu/đồ ăn, giữ ghế, tạo booking, thanh toán, xem vé QR và lịch sử đặt vé, sửa hồ sơ cá nhân |
| **EMPLOYEE** | Nhân viên rạp chiếu | Đăng nhập vào phân hệ `/employee`, quét/nhập mã vé QR, xem kết quả xác thực và đánh dấu vé đã sử dụng |
| **ADMIN** | Quản trị viên hệ thống | Toàn quyền quản lý danh mục Phim, Thể loại, Rạp, Phòng, Ghế, Suất chiếu, Giá vé, F&B/Combo, xem danh sách Booking & Dashboard cơ bản |

> [!NOTE]
> Vai trò `MANAGER` trong mã nguồn gốc được gộp vào `ADMIN` (hoặc `DEFER`) để tránh nhân đôi giao diện và logic phân quyền theo từng rạp trong giai đoạn MVP.
