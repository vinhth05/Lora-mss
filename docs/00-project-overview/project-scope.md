# Phạm Vi Dự Án (Project Scope) — LoraFilm MVP

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Trong phạm vi MVP (In-Scope — KEEP / SIMPLIFY)

- **Auth & User (`Member 01`):** Đăng ký, đăng nhập (JWT), phân quyền cơ bản (`CUSTOMER`, `EMPLOYEE`, `ADMIN`), quản lý hồ sơ cá nhân.
- **Movie & Cinema (`Member 02`):** Quản lý Phim, Thể loại, Media (poster/trailer URL), Rạp, Phòng chiếu, Ghế & Sơ đồ ghế, Suất chiếu, Giá vé cơ bản.
- **Food & Combo (`Member 03`):** Quản lý Danh mục đồ ăn/uống, Sản phẩm, Combo, Giá bán, Tồn kho cơ bản, Trạng thái còn/hết hàng.
- **Booking, Payment & Employee Verify (`Member 04`):** Kiểm tra ghế trống, giữ ghế tạm thời (chống đặt trùng), tạo Booking kèm Food, tính tổng tiền, thanh toán (Mock Payment — `PENDING APPROVAL`), sinh vé QR, lịch sử đặt vé, API quét/xác thực vé cho Employee.
- **Frontend & QA (`Member 05`):** Giao diện React 19 cho Customer, Admin, Employee; tích hợp API; validation; responsive; Unit/Component/E2E tests và chuẩn bị Demo.

## 2. Ngoài phạm vi MVP (Out-of-Scope — DEFER / REMOVE)

- `analytics-service` (AI forecast, anomaly detection, KPI pipeline).
- `promotion-service` (chiến dịch khuyến mãi, voucher, approval đa cấp).
- `score-service` (điểm thưởng, hạng thành viên, tích/đổi điểm).
- `notification-service` (JGit template sync, email/SMS/push phức tạp).
- HR & Payroll trong `user-service` (chấm công, bảng lương, ca làm việc, hồ sơ nhân sự).
- Auto-schedule bằng Google OR-Tools và TMDB auto-sync phức tạp trong `movie-service`.
- Kafka event mesh, Outbox/Inbox pattern, WebSocket Socket.IO (được đơn giản hóa sang REST polling hoặc giữ tùy chọn nếu cần — `DEFER`).
