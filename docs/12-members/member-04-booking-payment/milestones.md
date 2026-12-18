# Milestones Member 04 — `[MEMBER NAME 4]`

1. **M04-MS1:** Booking foundation (`booking-service` & `booking_db`, bỏ Kafka/Redis/Food cũ).
2. **M04-MS2:** Seat availability (gọi Movie layout + kiểm tra ghế đã giữ/đặt).
3. **M04-MS3:** Seat reservation (giữ ghế 10p bằng DB transaction, tự động hết hạn).
4. **M04-MS4:** Booking creation (`PENDING`, tích hợp Movie API).
5. **M04-MS5:** Food in checkout (gọi `food-service` validate & lưu snapshot F&B).
6. **M04-MS6:** Total price calculation (tính chuẩn tại backend: ghế + F&B).
7. **M04-MS7:** Mock Payment (`payment-service`, `payments` table, callback confirm Booking).
8. **M04-MS8:** QR ticket generation & Booking history APIs.
9. **M04-MS9:** Employee ticket verification & check-in APIs (chống quét trùng).
10. **M04-MS10:** Cancellation (`PENDING`) & Unit/Concurrency Tests.
