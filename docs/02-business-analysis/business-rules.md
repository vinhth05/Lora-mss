# Quy Tắc Nghiệp Vụ (Business Rules) — LoraFilm MVP

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Mã | Quy tắc nghiệp vụ | Dịch vụ thực thi |
|---|---|---|
| **BR-01** | Một ghế trong cùng một suất chiếu chỉ có thể được giữ (`HELD`) hoặc đặt (`CONFIRMED`) bởi tối đa 1 đơn hàng tại cùng thời điểm. | Booking Service |
| **BR-02** | Thời gian giữ ghế tạm thời (`SeatReservation`) tối đa là **10 phút** (có thể cấu hình qua `application.properties`). Quá hạn hệ thống tự giải phóng. | Booking Service |
| **BR-03** | Giá vé và giá đồ ăn/combo khi Checkout luôn được **tính lại ở Backend** dựa trên dữ liệu mới nhất từ Movie Service và Food Service, không tin tưởng giá gửi từ Client. | Booking Service |
| **BR-04** | Tổng tiền đơn hàng (`totalAmount`) = Tổng tiền ghế + Tổng tiền đồ ăn/combo. | Booking Service |
| **BR-05** | Chỉ tạo vé QR (`BookingTicket`) khi giao dịch thanh toán đạt trạng thái `SUCCESS`. | Booking & Payment |
| **BR-06** | Một vé QR chỉ được phép xác thực (`USED`) **duy nhất 1 lần**. Mọi lần quét tiếp theo đều bị từ chối. | Booking Service |
| **BR-07** | Không cho phép đặt số lượng đồ ăn vượt quá tồn kho hiện có (`stockQuantity`) hoặc sản phẩm đang ở trạng thái ngừng bán (`UNAVAILABLE`). | Food Service |
| **BR-08** | Chính sách hủy vé (`PENDING APPROVAL` — DEC-005): Đề xuất chỉ cho phép hủy đơn `PENDING`; đơn `CONFIRMED` không hoàn tiền trong MVP. | Booking Service |
