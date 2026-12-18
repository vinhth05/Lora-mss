# Đánh Giá Chuyển Đổi Sang MVP (Migration Assessment)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Chiến lược chuyển đổi

Thay vì copy nguyên trạng 11 service rồi xóa dần (dễ sót cấu hình Kafka/Redis/Eureka), đội ngũ sẽ **khởi tạo không gian MVP sạch** dựa trên thiết kế đã đơn giản hóa, đồng thời **tham chiếu có chọn lọc** logic nghiệp vụ đã được kiểm chứng từ mã nguồn gốc.

## 2. Đánh giá độ phức tạp chuyển đổi theo miền nghiệp vụ

| Miền nghiệp vụ | Độ phức tạp | Lý do chính |
|---|---|---|
| **Auth & User (Member 01)** | Thấp – Trung bình | Bỏ OAuth2, CCCD check, HR/Payroll; chỉ giữ Register, Login, JWT, Role, Profile |
| **Movie (Member 02)** | Trung bình | Phải lọc bỏ ~20 entity phụ (TMDB, OR-Tools, Maintenance, Closure) để giữ ~10 entity cốt lõi |
| **Food (Member 03)** | Trung bình | Cần tách mới hoàn toàn khỏi `booking-service`, thiết kế DB `food_db` riêng (Category, Product, Combo, Inventory) |
| **Booking & Payment (Member 04)** | Cao | Cần thay thế Redis/Socket.IO/Kafka bằng HTTP `RestClient` + DB Transaction giữ ghế, đồng thời tích hợp API từ cả Movie và Food |
| **Frontend & QA (Member 05)** | Trung bình | Giảm từ 14 feature modules xuống các luồng Customer, Admin, Employee cốt lõi; loại bỏ 40+ route thừa |
