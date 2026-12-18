# Kế Hoạch Kiểm Thử E2E (E2E Test Plan)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

1. **E2E-01 (Admin Setup):** Admin đăng nhập → Tạo Genre → Movie → Cinema → Auditorium + Seats → Showtime → Food Item & Combo.
2. **E2E-02 (Customer Purchase):** Customer đăng ký → Đăng nhập → Chọn Movie → Chọn Showtime → Chọn 2 ghế → Chọn 1 Combo → Checkout → Mock Payment Success → Thấy QR Code → Mở Booking History thấy đơn vừa đặt.
3. **E2E-03 (Employee Check-in):** Employee đăng nhập → Nhập/Quét mã QR từ E2E-02 → Thành công (`VALID` → `USED`) → Quét lại lần 2 → Bị từ chối.
