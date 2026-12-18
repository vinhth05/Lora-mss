# Chuẩn Xử Lý Lỗi API (API Error Standard)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

Tất cả các service sử dụng `@RestControllerAdvice` trả về cấu trúc lỗi thống nhất:

```json
{
  "success": false,
  "errorCode": "SEAT_ALREADY_RESERVED",
  "message": "Ghế A1 đã được giữ hoặc đặt bởi người dùng khác.",
  "details": [],
  "timestamp": "2026-12-18T10:05:00Z"
}
```

| HTTP Status | `errorCode` tiêu chuẩn | Ngữ cảnh |
|---|---|---|
| `400 Bad Request` | `VALIDATION_ERROR` | Dữ liệu đầu vào không hợp lệ (`@Valid`) |
| `401 Unauthorized` | `UNAUTHORIZED` | Thiếu hoặc JWT hết hạn/không hợp lệ |
| `403 Forbidden` | `ACCESS_DENIED` | Không đủ vai trò (`CUSTOMER` / `EMPLOYEE` / `ADMIN`) |
| `404 Not Found` | `RESOURCE_NOT_FOUND` | Không tìm thấy phim, suất chiếu, món ăn, booking, vé |
| `409 Conflict` | `SEAT_ALREADY_RESERVED`, `OUT_OF_STOCK`, `TICKET_ALREADY_USED` | Trùng ghế, hết tồn kho F&B, vé QR đã dùng |
| `500 Internal Server Error` | `INTERNAL_ERROR` | Lỗi hệ thống không mong muốn |
