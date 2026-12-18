# Đặc Tả Use Cases Cốt Lõi — LoraFilm MVP

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## UC-01: Đặt vé xem phim kèm đồ ăn (Book Tickets & Food)
- **Tác nhân:** Customer (đã đăng nhập)
- **Tiền điều kiện:** Suất chiếu đang mở bán; có ít nhất 1 ghế trống.
- **Luồng chính:**
  1. Customer chọn phim → rạp → suất chiếu.
  2. Hệ thống hiển thị sơ đồ ghế (gọi Movie API lấy layout + Booking API lấy ghế đã giữ/đã bán).
  3. Customer chọn 1–6 ghế → nhấn Tiếp tục → Booking Service giữ ghế tạm thời (10 phút).
  4. Customer tùy chọn thêm sản phẩm/combo từ Food Service.
  5. Customer xác nhận Checkout → Booking Service gọi Movie & Food API lấy giá chuẩn, tạo `Booking` trạng thái `PENDING`.
  6. Customer thực hiện thanh toán qua Payment Service → thành công → Booking chuyển `CONFIRMED`, sinh `BookingTicket` kèm mã QR, trừ tồn kho Food.
- **Luồng ngoại lệ:** Ghế đã bị người khác giữ → trả lỗi `409 Conflict`, yêu cầu chọn lại ghế. Hết thời gian giữ ghế → tự động giải phóng ghế.

## UC-02: Soát vé QR tại rạp (Verify QR Ticket)
- **Tác nhân:** Employee (đã đăng nhập)
- **Luồng chính:**
  1. Employee mở màn hình quét QR, quét mã hoặc nhập `ticketCode`.
  2. Booking Service kiểm tra mã vé: tồn tại, thuộc Booking `CONFIRMED`, chưa từng check-in.
  3. Hệ thống ghi nhận thời gian check-in, chuyển trạng thái vé sang `USED`, trả về thông tin phim/suất/ghế hợp lệ.
- **Luồng ngoại lệ:** Vé đã có trạng thái `USED` → trả lỗi `409 Conflict` kèm thời điểm đã quét trước đó.

## UC-03: Quản lý danh mục F&B & Combo (Admin Manage Food)
- **Tác nhân:** Admin
- **Luồng chính:** Admin tạo danh mục → tạo sản phẩm (tên, giá, tồn kho, trạng thái) → tạo combo (chọn các sản phẩm thành phần và giá combo) tại Food Service.
