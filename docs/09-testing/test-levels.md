# Các Cấp Độ Kiểm Thử (Test Levels)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

| Cấp độ | Phạm vi | Người chịu trách nhiệm |
|---|---|---|
| **Unit Test** | Service logic (tính giá vé, tính combo, trừ tồn kho, state transition) | M01, M02, M03, M04 |
| **Component Test** | React UI components (`SeatMapGrid`, `FoodItemCard`, `LoginForm`) | M05 |
| **API / Integration Test** | Controller + DB + gọi chéo `RestClient` | M01–M04 |
| **Concurrency Test** | 2 request giữ cùng 1 ghế tại cùng thời điểm | M04 |
| **E2E & Acceptance Test** | Toàn bộ luồng Customer, Admin, Employee trên giao diện thật | M05 & M01 |
