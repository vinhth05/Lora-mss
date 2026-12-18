# Tuyên Ngôn Dự Án (PROJECT CHARTER) — LoraFilm MVP

**Chủ sở hữu tài liệu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18  
**Trạng thái:** `PLANNING ONLY — AWAITING APPROVAL`

---

## 1. Thông tin chung

| Hạng mục | Chi tiết |
|---|---|
| **Tên dự án** | LoraFilm MVP (Hệ thống Đặt vé Xem phim & Đồ ăn/Đồ uống) |
| **Mã nguồn tham chiếu (READ-ONLY)** | `d:\OJT\New folder\hcm26_cpl_java_05_group3` |
| **Không gian lập kế hoạch** | `D:\KY8\MSS\Lorafilm` |
| **Quy mô đội ngũ** | Chính xác 5 thành viên |
| **Hình thức** | Đồ án / Dự án học thuật chuẩn MVP (Java 21, Spring Boot 3.3.5, React 19, MySQL 8) |

---

## 2. Lý do hình thành dự án

Hệ thống LoraFilm gốc sở hữu kiến trúc enterprise lớn với **11 service Java** (`eureka-server`, `api-gateway`, `auth`, `user`, `movie`, `booking`, `payment`, `notification`, `promotion`, `score`, `analytics`), hàng trăm bảng dữ liệu, Kafka, Redis, Socket.IO, Google OR-Tools và JGit. Mức độ phức tạp này vượt quá nhu cầu một sản phẩm MVP học thuật cho nhóm 5 người và gây rủi ro cao về tích hợp, cấu hình hạ tầng và bảo trì.

Dự án **LoraFilm MVP** tái quy hoạch hệ thống nhằm:
- Giữ lại luồng giá trị cốt lõi cho **Customer**, **Admin**, và **Employee**.
- Tách riêng **Movie Service** và **Food Service** thành hai ranh giới nghiệp vụ độc lập.
- Loại bỏ/hoãn các module enterprise không thiết yếu (Analytics, Promotion nâng cao, Score/Loyalty, HR/Payroll, Auto-schedule OR-Tools, Kafka event mesh phức tạp).
- Thiết lập hợp đồng API, CSDL, quy chuẩn code và quy trình làm việc rõ ràng cho 5 thành viên.

---

## 3. Cơ cấu 5 thành viên

| Mã | Thành viên | Vai trò chính | Phạm vi sở hữu |
|---|---|---|---|
| **Member 01** | **Trần Hiển Vinh** | Team Lead / Solution Architect | Auth, User, API Gateway (nếu giữ), Standards, API Contracts, Integration, Review, Acceptance |
| **Member 02** | `[MEMBER NAME 2]` | Movie Service Developer | Movie, Genre, Media, Cinema, Auditorium, Seat, Seat Layout, Showtime, Basic Pricing |
| **Member 03** | `[MEMBER NAME 3]` | Food Service Developer | Food/Drink Categories, Products, Combos, Pricing, Basic Inventory, Availability |
| **Member 04** | `[MEMBER NAME 4]` | Booking & Payment Developer | Seat Availability, Seat Reservation, Booking, Food in Checkout, Payment, QR Ticket, Employee Verify |
| **Member 05** | `[MEMBER NAME 5]` | Frontend & QA Developer | React 19 UI (Customer, Admin, Employee), API Integration, Form Validation, Responsive, Testing, Demo |

---

## 4. Ràng buộc cốt lõi

1. **Tách biệt Movie và Food:** Food Service tuyệt đối không nằm trong Movie Service và không dùng chung entity/repository. Booking Service chỉ giao tiếp qua API, không truy cập trực tiếp DB của Movie hoặc Food.
2. **Quy chuẩn kỹ thuật:** Sử dụng `application.properties`, **không dùng Lombok**, **không dùng Flyway**, controller mỏng, dùng DTO cho API, kiểm tra dữ liệu đầu vào, quản lý transaction hợp lý.
3. **Kiểm soát pha (Phase Gate):** Mọi phase từ Phase 00 đến Phase 10 phải có phê duyệt của Project Owner trước khi chuyển tiếp.

---

## 5. Tài liệu liên quan

- [project-overview.md](docs/00-project-overview/project-overview.md)
- [project-scope.md](docs/00-project-overview/project-scope.md)
- [team-structure.md](docs/07-team-and-work/team-structure.md)
- [master-roadmap.md](docs/08-roadmap-and-phases/master-roadmap.md)
