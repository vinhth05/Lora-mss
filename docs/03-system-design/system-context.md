# Ngữ Cảnh Hệ Thống (System Context)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

```mermaid
flowchart LR
    CUS[Customer] -->|Đặt vé, chọn F&B, thanh toán, xem QR| SYS[Hệ thống LoraFilm MVP]
    ADM[Admin] -->|Quản lý Phim, Rạp, Suất chiếu, F&B, Xem Booking| SYS
    EMP[Employee] -->|Quét và xác thực vé QR| SYS
    SYS -->|Lưu trữ dữ liệu| DB[(MySQL 8.0)]
```

## Tương tác bên ngoài
- **MVP không phụ thuộc dịch vụ bên thứ ba bắt buộc** (không yêu cầu TMDB API key, Cloudinary key, SMTP server hay VNPay merchant key để chạy và demo thành công).
- Ảnh poster phim và ảnh đồ ăn hỗ trợ nhập URL trực tiếp hoặc dùng ảnh tĩnh nội bộ trong giai đoạn MVP.
