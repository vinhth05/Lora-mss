# Đặc Tả Booking API (`booking-service`)

**Chủ sở hữu:** Member 04 — `[MEMBER NAME 4]`  
**Ngày cập nhật:** 2026-12-18

---

## 1. Customer APIs (`CUSTOMER`)
| Method | Endpoint | Mô tả |
|---|---|---|
| `GET` | `/api/showtimes/{showtimeId}/seats` | Lấy sơ đồ ghế kết hợp trạng thái `AVAILABLE` / `HELD` / `BOOKED` |
| `POST` | `/api/seat-reservations/hold` | Giữ danh sách ghế trong 10 phút cho suất chiếu |
| `POST` | `/api/bookings` | Tạo Booking `PENDING` từ ghế đã giữ + danh sách Food/Combo |
| `GET` | `/api/bookings/me` | Xem lịch sử đặt vé của khách hàng đang đăng nhập |
| `GET` | `/api/bookings/{publicId}` | Xem chi tiết Booking & mã vé QR (`VALID` / `USED`) |
| `POST` | `/api/bookings/{publicId}/cancel` | Hủy Booking đang ở trạng thái `PENDING` |

## 2. Admin APIs (`ADMIN`)
| Method | Endpoint | Mô tả |
|---|---|---|
| `GET` | `/api/admin/bookings` | Xem danh sách tất cả đơn đặt vé (lọc theo trạng thái, ngày) |
| `GET` | `/api/admin/dashboard/summary` | Thống kê cơ bản: tổng đơn, tổng vé bán, tổng doanh thu |

## 3. Internal APIs (Cho `payment-service`)
| Method | Endpoint | Mô tả |
|---|---|---|
| `GET` | `/internal/bookings/{publicId}` | Lấy `totalAmount` và trạng thái đơn để khởi tạo thanh toán |
| `POST` | `/internal/bookings/{publicId}/confirm` | Xác nhận thanh toán thành công → sinh QR Ticket + gọi Food trừ tồn kho |
| `POST` | `/internal/bookings/{publicId}/fail` | Xử lý thanh toán thất bại / hết hạn |
