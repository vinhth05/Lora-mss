# Hành Trình Khách Hàng (Customer Journey)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

```mermaid
flowchart LR
    A[Trang chủ / Danh sách phim] --> B[Chi tiết phim & Lịch chiếu]
    B --> C[Chọn ghế trên sơ đồ]
    C --> D{Đã đăng nhập?}
    D -- Chưa --> E[Đăng nhập / Đăng ký]
    E --> C
    D -- Rồi --> F[Chọn Đồ ăn & Combo]
    F --> G[Trang Checkout & Xác nhận]
    G --> H[Thanh toán Mock Payment]
    H -- Thành công --> I[Trang Kết quả & Vé QR]
    H -- Thất bại --> J[Trang Thanh toán thất bại]
    I --> K[Lịch sử đặt vé]
```

## Các điểm chạm chính
1. **Khám phá:** Trang chủ hiển thị phim đang chiếu/sắp chiếu, hỗ trợ tìm kiếm nhanh.
2. **Chọn suất & ghế:** Hiển thị rõ màu sắc ghế Thường / VIP / Đã bán / Đang chọn và đồng hồ đếm ngược giữ ghế 10 phút.
3. **Chọn F&B:** Danh sách bắp, nước, combo lấy từ Food Service; cho phép bỏ qua nếu không mua.
4. **Thanh toán & Nhận vé:** Hiển thị mã QR rõ nét kèm mã đặt vé, tên phim, rạp, phòng, ghế và danh sách F&B đã đặt.
