# Đặc Tả Từng Màn Hình (Page Specification)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

| Màn hình | API sử dụng | Trạng thái UI bắt buộc | Validation chính |
|---|---|---|---|
| `LoginPage` / `RegisterPage` | `POST /api/auth/login`, `/register` | Loading, Error banner, Redirect theo Role | Email hợp lệ, password >= 6 ký tự |
| `MovieListPage` / `MovieDetailPage` | `GET /api/movies`, `/genres`, `/showtimes` | Skeleton loading, Empty state khi không có suất chiếu | — |
| `SeatSelectionPage` | `GET /api/showtimes/{id}/seats`, `POST /api/seat-reservations/hold` | Sơ đồ màu ghế (Trống/VIP/Đã bán/Đang chọn), Countdown 10p | Tối thiểu 1 ghế, tối đa 6 ghế/lần |
| `FoodSelectionPage` | `GET /api/foods/items`, `/combos` | Card món ăn, nút `+`/`-`, nút "Bỏ qua bước này" | Số lượng >= 0, không vượt `stockQuantity` |
| `CheckoutPage` | `POST /api/bookings`, `POST /api/payments/create` | Hiển thị chi tiết vé + F&B + tổng tiền | Bắt buộc có ghế đã giữ còn hạn |
| `MockPaymentPage` | `POST /api/payments/mock/callback` | 2 nút rõ ràng: "Thanh toán Thành công" & "Giả lập Thất bại" | — |
| `BookingResultPage` | `GET /api/bookings/{id}` | Hiển thị mã QR rõ nét, thông tin suất & F&B | — |
| `EmployeeTicketScanPage` | `POST /api/employee/tickets/verify`, `/check-in` | Camera QR + ô nhập tay, Banner Xanh (Hợp lệ) / Đỏ (Từ chối) | Mã vé không được để trống |
| `Admin*Pages` | `/api/admin/**` | Bảng dữ liệu, Modal Thêm/Sửa, Confirm Xóa, Toast thông báo | Bắt buộc nhập các trường `required` |
