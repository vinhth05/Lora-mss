# Tổng Quan Dự Án (Project Overview) — LoraFilm MVP

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Bối cảnh

Hệ thống **LoraFilm** hiện tại (`d:\OJT\New folder\hcm26_cpl_java_05_group3`) là một nền tảng đặt vé xem phim quy mô enterprise gồm 11 dịch vụ Spring Boot (`eureka-server`, `api-gateway`, `auth-service`, `user-service`, `movie-service`, `booking-service`, `payment-service`, `notification-service`, `promotion-service`, `score-service`, `analytics-service`) và một ứng dụng frontend React 19 + Vite 8 (`client/`).

Qua kiểm toán thực tế, hệ thống gốc có nhiều tính năng phức tạp vượt quá nhu cầu MVP (như Kafka Outbox/Inbox, Google OR-Tools auto-scheduling, JGit template sync, HR/Payroll, Loyalty Score, Analytics AI/Forecasting), đồng thời **nghiệp vụ Food (đồ ăn/đồ uống/combo) đang bị gắn chặt bên trong `booking-service`**.

## 2. Định hướng LoraFilm MVP

Dự án **LoraFilm MVP** tái cấu trúc kế hoạch phát triển cho nhóm **5 thành viên** với mục tiêu:
- Tập trung 100% vào luồng giá trị cốt lõi: **Xem phim → Chọn rạp/suất chiếu → Chọn ghế → Chọn đồ ăn/combo → Checkout & Thanh toán → Nhận vé QR → Nhân viên quét vé**.
- Tách riêng **Movie Service** và **Food Service** thành hai ranh giới nghiệp vụ độc lập.
- Đơn giản hóa hạ tầng, loại bỏ phụ thuộc nặng (Kafka, Redis cluster, Eureka nếu không cần thiết) để đảm bảo 5 thành viên có thể phát triển, kiểm thử và demo trơn tru.

## 3. Tài liệu liên quan

- [project-objectives.md](project-objectives.md)
- [project-scope.md](project-scope.md)
- [audit-summary.md](../01-source-audit/audit-summary.md)
- [architecture-options.md](../03-system-design/architecture-options.md)
