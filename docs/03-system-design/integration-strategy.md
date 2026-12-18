# Chiến Lược Tích Hợp (Integration Strategy)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Nguyên tắc giao tiếp giữa các Service

1. **Đồng bộ qua HTTP/REST:** Sử dụng `RestClient` (Spring Boot 3.3.5), định dạng JSON, timeout kết nối 3s / đọc 5s.
2. **Bảo mật nội bộ:** Các endpoint `/internal/**` chỉ cho phép gọi nội bộ giữa các service (qua header `X-Internal-Token` cấu hình trong `application.properties`, không mở ra ngoài qua API Gateway).
3. **Không dùng Kafka/Outbox trong MVP:** Mọi cập nhật trạng thái (như trừ tồn kho Food khi Booking thành công, xác nhận Booking khi Payment thành công) thực hiện qua lời gọi HTTP đồng bộ có kiểm tra idempotency cơ bản.

## 2. Luồng tích hợp khi Checkout & Thanh toán

```mermaid
sequenceDiagram
    actor C as Customer
    participant B as Booking Service
    participant M as Movie Service
    participant F as Food Service
    participant P as Payment Service

    C->>B: POST /api/bookings (showtimeId, seatIds, foodItems)
    B->>M: GET /internal/showtimes/{id}/validate-seats
    M-->>B: Giá vé chuẩn & thông tin suất chiếu
    B->>F: POST /internal/foods/validate-and-reserve
    F-->>B: Giá F&B chuẩn & xác nhận đủ tồn kho
    B-->>C: Booking PENDING (totalAmount)

    C->>P: POST /api/payments/mock/pay (bookingPublicId)
    P->>B: POST /internal/bookings/{id}/confirm-payment
    B-->>P: 200 OK (Booking CONFIRMED + QR Ticket)
    P-->>C: Thanh toán thành công
```
