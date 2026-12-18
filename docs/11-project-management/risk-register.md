# Sổ Đăng Ký Rủi Ro (Risk Register)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Mã | Rủi ro | Xác suất | Tác động | Biện pháp phòng ngừa / Giảm thiểu |
|---|---|---|---|---|
| **RSK-01** | Chậm chốt kiến trúc (Option A vs B) hoặc tên Member 02–05 | Trung bình | Cao | Đánh dấu `PENDING APPROVAL` rõ ràng, xin Project Owner duyệt ngay trước Phase 02 |
| **RSK-02** | Lỗi đặt trùng ghế khi nhiều người chọn cùng lúc | Cao | Rất cao | Dùng DB Transaction + Unique/Lock trên `(showtime_public_id, seat_public_id)` ở trạng thái `HELD`/`CONFIRMED` |
| **RSK-03** | Lệch hợp đồng DTO giữa Booking với Movie/Food/Frontend | Trung bình | Cao | Đóng băng API Contract ở Phase 03; mọi thay đổi phải qua Member 01 review |
| **RSK-04** | Xung đột file khi 5 người dùng AI Agent song song | Cao | Trung bình | Cô lập nhánh Git riêng cho từng thành viên; mỗi người chỉ sửa thư mục service mình sở hữu |
| **RSK-05** | Ôm đồm tính năng enterprise từ mã nguồn gốc (TMDB, Kafka, HR) | Trung bình | Cao | Tuân thủ nghiêm bảng phân loại `DEFER`/`REMOVE` ở Phase 01 |
