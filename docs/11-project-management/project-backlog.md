# Master Backlog — LoraFilm MVP

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18  
**Lưu ý:** Tất cả các hạng mục triển khai hiện ở trạng thái **`NOT STARTED`**.

---

| ID | Tiêu đề | Mô tả ngắn | Owner | Ưu tiên | Phase | Phụ thuộc | Tiêu chí nghiệm thu | Trạng thái |
|---|---|---|---|---|---|---|---|---|
| **AUTH-001** | Auth Service Core | Đăng ký, đăng nhập, JWT, Refresh Token | M01 | P0 | Phase 05 | Phase 04 | Pass Unit Test JWT & Login/Register | `NOT STARTED` |
| **AUTH-002** | API Gateway Routing | Định tuyến + JWT Filter cho 6 services | M01 | P0 | Phase 05 | AUTH-001 | Request có JWT qua Gateway thành công | `NOT STARTED` |
| **USER-001** | User Profile & Internal | Xem/sửa profile, `/internal/users` | M01 | P0 | Phase 05 | AUTH-001 | Tạo profile tự động khi đăng ký | `NOT STARTED` |
| **MOV-001** | Movie & Genre Catalog | CRUD Phim, Thể loại, Media URL & Search | M02 | P0 | Phase 05 | Phase 04 | API lọc phim theo tên/thể loại chuẩn | `NOT STARTED` |
| **MOV-002** | Cinema, Room & Seat | CRUD Rạp, Phòng chiếu, Sinh sơ đồ ghế | M02 | P0 | Phase 05 | MOV-001 | Lấy được layout ghế theo phòng | `NOT STARTED` |
| **MOV-003** | Showtime & Pricing | CRUD Suất chiếu, Giá vé, Internal API | M02 | P0 | Phase 05 | MOV-002 | `/internal/showtimes/{id}/calculate-seats` đúng | `NOT STARTED` |
| **FOOD-001** | Food Service Setup | Khởi tạo `food-service` & `food_db` | M03 | P0 | Phase 05 | Phase 04 | Service chạy độc lập, không chung DB Movie | `NOT STARTED` |
| **FOOD-002** | Category, Item & Combo | CRUD Danh mục, Món, Combo, Giá & Tồn kho | M03 | P0 | Phase 05 | FOOD-001 | Admin thêm/sửa/xóa được Món & Combo | `NOT STARTED` |
| **FOOD-003** | Food Internal APIs | Validate, tính giá & trừ/hoàn tồn kho | M03 | P0 | Phase 05 | FOOD-002 | Chặn vượt tồn kho, trừ kho chính xác | `NOT STARTED` |
| **BOOK-001** | Seat Availability & Hold | Xem ghế trống + Giữ ghế 10p chống trùng | M04 | P0 | Phase 05 | MOV-003 | 2 request cùng giữ 1 ghế → 1 pass, 1 lỗi 409 | `NOT STARTED` |
| **BOOK-002** | Booking & Food Checkout | Tạo đơn kèm F&B, tính tổng tiền chuẩn | M04 | P0 | Phase 05 | BOOK-001, FOOD-003 | `totalAmount` = tiền ghế + tiền F&B | `NOT STARTED` |
| **PAY-001** | Mock Payment & QR Ticket | Thanh toán Mock → Confirm Booking → Sinh QR | M04 | P0 | Phase 05 | BOOK-002 | Thanh toán xong có QR & trừ kho Food | `NOT STARTED` |
| **BOOK-003** | Employee Verify & History | Quét/xác thực vé QR, chống quét lại, Lịch sử | M04 | P0 | Phase 05 | PAY-001 | Quét lần 2 trả về `409 TICKET_ALREADY_USED` | `NOT STARTED` |
| **FE-001** | Shell, Routing & Auth UI | Layout, Route Guards, Login/Register/Profile | M05 | P0 | Phase 06 | AUTH-001 | Đăng nhập lưu token & phân luồng theo Role | `NOT STARTED` |
| **FE-002** | Customer Booking Flow | Phim → Suất → Ghế → F&B → Checkout → QR | M05 | P0 | Phase 06 | FE-001 | Hoàn thành luồng đặt vé trên giao diện | `NOT STARTED` |
| **FE-003** | Employee & Admin UI | Trang quét QR Employee & các trang Admin CRUD | M05 | P0 | Phase 06 | FE-001 | Admin tạo dữ liệu mẫu & Employee quét vé | `NOT STARTED` |
| **INT-001** | System Integration | Tích hợp 11 bước End-to-End toàn hệ thống | M01–M05 | P0 | Phase 07 | FE-002, FE-003 | 11/11 bước tích hợp hoạt động thông suốt | `NOT STARTED` |
| **QA-001** | E2E Testing & Demo Prep | Chạy Test Scenarios, E2E & Kịch bản Demo | M05 | P0 | Phase 08–10 | INT-001 | 0 lỗi Critical/High, sẵn sàng Demo | `NOT STARTED` |
