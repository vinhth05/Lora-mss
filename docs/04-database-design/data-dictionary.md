# Từ Điển Dữ Liệu (Data Dictionary)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## Quy ước Enum & Kiểu dữ liệu chuẩn

| Tên Enum / Trường | Giá trị hợp lệ | Ghi chú |
|---|---|---|
| `RoleName` | `CUSTOMER`, `EMPLOYEE`, `ADMIN` | Lưu dạng `VARCHAR(30)` (`@Enumerated(EnumType.STRING)`) |
| `MovieStatus` | `COMING_SOON`, `NOW_SHOWING`, `ENDED` | Trạng thái hiển thị phim |
| `BookingStatus` | `PENDING`, `CONFIRMED`, `CANCELLED`, `EXPIRED` | Vòng đời đơn đặt vé |
| `SeatReservationStatus` | `HELD`, `CONFIRMED`, `RELEASED` | Trạng thái giữ ghế |
| `TicketStatus` | `VALID`, `USED`, `CANCELLED` | Trạng thái vé QR |
| `PaymentStatus` | `PENDING`, `SUCCESS`, `FAILED` | Trạng thái giao dịch |
| `Money` (Số tiền) | `DECIMAL(12, 2)` (VND) | Dùng `BigDecimal` trong Java, tuyệt đối không dùng `double`/`float` |
| `DateTime` | `DATETIME(6)` (UTC hoặc `Asia/Ho_Chi_Minh`) | Thống nhất `LocalDateTime` / `Instant` ISO-8601 trên JSON |
