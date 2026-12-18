# Hành Trình Nhân Viên (Employee Journey)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

```mermaid
flowchart LR
    A[Đăng nhập EMPLOYEE] --> B[Trang Soát vé QR]
    B --> C[Quét camera / Nhập mã vé]
    C --> D[Gọi API Verify Ticket]
    D -- Hợp lệ --> E[Hiển thị XANH: Cho phép vào rạp]
    D -- Đã sử dụng / Sai mã --> F[Hiển thị ĐỎ: Từ chối & Lý do]
```

## Yêu cầu trải nghiệm
- Thao tác quét hoặc nhập mã phải nhanh (< 2 giây).
- Kết quả phân biệt trực quan bằng màu sắc (Xanh lá = Hợp lệ, Đỏ = Từ chối) kèm thông tin phim, phòng chiếu, số ghế và danh sách F&B (nếu có) để nhân viên đối chiếu.
