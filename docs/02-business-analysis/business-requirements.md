# Yêu Cầu Nghiệp Vụ (Business Requirements) — LoraFilm MVP

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Bảng phân loại tính năng từ mã nguồn gốc (KEEP / SIMPLIFY / DEFER / REMOVE)

| Nhóm tính năng | Nguồn gốc | Phân loại | Lý do quyết định |
|---|---|---|---|
| Đăng ký, Đăng nhập, JWT, Role | `auth-service` | **SIMPLIFY** | Giữ xác thực cốt lõi; bỏ OAuth2, OTP email phức tạp, CCCD check |
| Hồ sơ cá nhân (User Profile) | `user-service` | **SIMPLIFY** | Giữ thông tin tài khoản cơ bản; bỏ HR, Payroll, Chấm công, Nghỉ phép |
| Quản lý Phim, Thể loại, Media | `movie-service` | **SIMPLIFY** | Giữ CRUD phim/thể loại/media URL; bỏ TMDB sync, Credits/People |
| Rạp, Phòng chiếu, Ghế, Suất chiếu, Giá vé | `movie-service` | **SIMPLIFY** | Giữ CRUD & giá vé cơ bản theo suất/loại ghế; bỏ OR-Tools auto-schedule, Maintenance |
| Đồ ăn, Thức uống, Combo, Tồn kho | `booking-service` (`food.*`) | **KEEP & EXTRACT** | Tách thành `Food Service` độc lập để đảm bảo ranh giới nghiệp vụ |
| Giữ ghế, Đặt vé, Checkout, Vé QR | `booking-service` | **SIMPLIFY** | Giữ luồng cốt lõi; thay Redis/Kafka/Socket.IO bằng DB transaction + HTTP |
| Thanh toán (Mock Payment) | `payment-service` | **SIMPLIFY** | Giữ Mock Payment (`PENDING APPROVAL`); hoãn VNPay/MoMo/Cash session |
| Quét & xác thực vé QR (Employee) | `booking-service` | **KEEP** | Tính năng cốt lõi của nhân viên soát vé |
| Khuyến mãi, Điểm thưởng, Thông báo, Phân tích | `promotion`, `score`, `notification`, `analytics` | **DEFER** | Không cần thiết cho MVP; giữ ngoài phạm vi để đảm bảo tiến độ 5 người |
| Quản trị Audit Governance, Approval đa cấp | `auth`, `promotion`, `user` | **REMOVE** | Quá tải cho quy mô MVP học thuật |
