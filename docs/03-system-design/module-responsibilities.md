# Trách Nhiệm Từng Module (Module Responsibilities)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. API Gateway (`Member 01`)
- Điểm tiếp nhận duy nhất từ Frontend (`:8080`).
- Xác thực JWT (ngoại trừ các route public: `/api/auth/**`, `/api/movies/**`, `/api/cinemas/**`, `/api/showtimes/**`, `/api/foods/**`).
- Gắn header định danh (`X-User-Id`, `X-User-Role`) trước khi chuyển tiếp xuống các service nội bộ.

## 2. Auth & User Services (`Member 01`)
- **Auth:** Đăng ký, đăng nhập, cấp phát & làm mới JWT, kiểm tra vai trò (`CUSTOMER`, `EMPLOYEE`, `ADMIN`).
- **User:** Lưu và cập nhật thông tin hồ sơ người dùng (họ tên, SĐT, email, avatar URL).

## 3. Movie Service (`Member 02`)
- Quản lý danh mục Phim, Thể loại, Media (poster/trailer).
- Quản lý Rạp, Phòng chiếu, Loại ghế, Sơ đồ ghế.
- Quản lý Suất chiếu và Giá vé cơ bản theo suất/loại ghế.
- Cung cấp Internal API cho Booking Service tra cứu thông tin suất chiếu, ghế và giá vé.

## 4. Food Service (`Member 03`)
- Quản lý Danh mục đồ ăn/uống, Sản phẩm (`FoodItem`), Combo (`FoodCombo`), Giá bán, Tồn kho cơ bản và Trạng thái mở bán.
- Cung cấp Customer API xem menu F&B và Internal API cho Booking Service kiểm tra giá, kiểm tra tồn kho và trừ/hoàn tồn kho.

## 5. Booking & Payment Services (`Member 04`)
- **Booking:** Kiểm tra ghế trống (kết hợp Movie layout + Booking reservations), giữ ghế 10 phút, tạo đơn đặt vé kèm đồ ăn, tính tổng tiền, sinh mã QR vé, lịch sử đặt vé, xác thực vé QR cho Employee.
- **Payment:** Khởi tạo giao dịch thanh toán (Mock Payment), xử lý kết quả thanh toán và callback cập nhật trạng thái Booking.
