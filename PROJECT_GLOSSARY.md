# Bảng Thuật Ngữ Dự Án (PROJECT GLOSSARY) — LoraFilm MVP

**Chủ sở hữu tài liệu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Thuật ngữ | Định nghĩa trong ngữ cảnh LoraFilm MVP |
|---|---|
| **Auditorium** | Phòng chiếu phim thuộc một rạp (`Cinema`), chứa sơ đồ ghế (`Seat`) và lịch chiếu (`Showtime`). |
| **Booking** | Đơn đặt vé xem phim của khách hàng, có thể kèm theo đồ ăn/đồ uống (`FoodOrder`/`BookingFoodItem`) và liên kết với giao dịch thanh toán (`Payment`). |
| **Cinema** | Rạp chiếu phim vật lý, quản lý nhiều phòng chiếu (`Auditorium`). |
| **Combo** | Gói kết hợp nhiều sản phẩm F&B (ví dụ: 1 bắp + 2 nước) được bán với giá ưu đãi, thuộc quyền sở hữu của **Food Service**. |
| **F&B / Concession** | Đồ ăn, thức uống và combo bán kèm khi đặt vé hoặc tại quầy, do **Food Service** quản lý độc lập. |
| **Hold / Seat Reservation** | Trạng thái giữ ghế tạm thời (ví dụ 10 phút) trong lúc khách hàng thực hiện checkout và thanh toán để tránh đặt trùng ghế. |
| **MVP (Minimum Viable Product)** | Phiên bản sản phẩm khả dụng tối thiểu, đầy đủ luồng nghiệp vụ cốt lõi, ổn định và dễ kiểm thử. |
| **PENDING APPROVAL** | Nhãn đánh dấu các quyết định kiến trúc, phạm vi hoặc quy chuẩn đang chờ Project Owner phê duyệt chính thức. |
| **Public ID (`publicId`)** | Mã định danh công khai dạng UUID/String dùng trên API và URL thay cho khóa chính tự tăng (`id` Long) nội bộ. |
| **QR Ticket** | Mã vé điện tử (QR code / ticket code) sinh ra sau khi Booking thanh toán thành công, dùng để nhân viên (`Employee`) quét xác thực vào rạp. |
| **Showtime** | Suất chiếu cụ thể của một bộ phim (`Movie`) tại một phòng chiếu (`Auditorium`) vào khung giờ xác định kèm giá vé cơ bản. |
| **KEEP / SIMPLIFY / DEFER / REMOVE** | 4 mức phân loại tính năng từ mã nguồn gốc: Giữ nguyên cho MVP / Đơn giản hóa / Hoãn sang giai đoạn sau / Loại bỏ khỏi MVP. |
