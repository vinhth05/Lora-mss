# Kịch Bản Kiểm Thử Trọng Tâm (Test Scenarios)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

| Mã | Kịch bản | Kết quả mong đợi |
|---|---|---|
| **TS-01** | Khách hàng đăng ký mới & đăng nhập | Trả về JWT hợp lệ, profile được tạo trong `user_db` |
| **TS-02** | Đặt vé kèm 2 ghế VIP + 1 Combo F&B | `totalAmount` = `(2 * (basePrice + VIP surcharge)) + comboPrice` |
| **TS-03 (Concurrency)** | 2 user A và B cùng bấm giữ ghế `A1` một lúc | 1 người thành công (`200`), 1 người nhận `409 SEAT_ALREADY_RESERVED` |
| **TS-04 (Negative)** | Đặt số lượng bắp > `stockQuantity` | Trả về `409 OUT_OF_STOCK`, không tạo Booking |
| **TS-05 (Negative)** | Quét lại mã QR đã ở trạng thái `USED` | Trả về `409 TICKET_ALREADY_USED`, hiển thị cảnh báo đỏ trên UI |
| **TS-06 (Security)** | Customer gọi `/api/admin/movies` | Trả về `403 ACCESS_DENIED` |
