# Phase 07 — Kế Hoạch Tích Hợp (Integration Plan)

**Trạng thái:** `NOT STARTED` | **Cổng phê duyệt:** Member 01 (Vinh) nghiệm thu 11 bước

## Thứ tự tích hợp bắt buộc (11 bước)
1. **Auth & User:** Đăng ký → tự động tạo Profile → Đăng nhập → JWT qua Gateway.
2. **Movie Catalog:** Admin tạo Phim/Thể loại → Customer xem & tìm kiếm.
3. **Cinema & Showtime:** Admin tạo Rạp/Phòng/Ghế/Suất chiếu → Customer xem lịch chiếu.
4. **Food Catalog:** Admin tạo Danh mục/Sản phẩm/Combo → Customer xem menu F&B.
5. **Seat Availability:** Customer mở sơ đồ ghế kết hợp Movie layout + Booking reservations.
6. **Booking:** Giữ ghế 10p → Tạo Booking `PENDING`.
7. **Food Checkout:** Gắn Food/Combo vào Booking → Booking gọi Food API tính tổng tiền chuẩn.
8. **Payment:** Thanh toán Mock → Payment gọi Booking xác nhận `CONFIRMED` + Food trừ tồn kho.
9. **QR Ticket:** Sinh mã QR → Hiển thị trên trang Kết quả & Lịch sử đặt vé.
10. **Employee Verification:** Employee quét/nhập mã QR → Đánh dấu `USED` → Chặn quét lại.
11. **Admin Management:** Admin xem danh sách Booking & Dashboard tổng quan.
