# Danh Sách Nợ Kỹ Thuật (Technical Debt)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| Mã | Vấn đề phát hiện trong mã nguồn gốc | Mức độ | Hướng xử lý trong MVP |
|---|---|---|---|
| **TD-01** | Nghiệp vụ Food (`com.lorafilm.booking.food.*`) nằm lẫn trong `booking-service` | Cao | Tách hoàn toàn thành `food-service` độc lập |
| **TD-02** | Phiên bản `jjwt` không đồng nhất (`0.12.6`, `0.12.3` ở `booking`, `0.11.5` ở `analytics`/`score`) | Trung bình | Thống nhất `jjwt` `0.12.6` trên toàn bộ MVP |
| **TD-03** | Dependency thừa trong `pom.xml`: `lombok` ở `movie`/`analytics`/`score`, `spring-kafka` ở `movie`, `mapstruct` ở `auth` | Thấp | Loại bỏ toàn bộ dependency không dùng; tuyệt đối không dùng Lombok |
| **TD-04** | `user-service` gộp cả HR/Payroll/Chấm công làm phình entity và controller | Cao | Tách bỏ HR/Payroll khỏi MVP, chỉ giữ Profile & User cơ bản |
| **TD-05** | Hệ thống Outbox/Inbox/Retry/DLQ/Redis Lock/Kafka quá nặng cho nhóm 5 người | Cao | Dùng HTTP `RestClient` đồng bộ và `@Transactional` DB cho MVP |
| **TD-06** | Frontend có 8 trang `*Page.jsx` không còn được route nào sử dụng và thiếu E2E test | Trung bình | Dọn sạch route thừa, chỉ dựng các màn hình MVP thiết yếu |
| **TD-07** | Thiếu `.editorconfig` và `.gitattributes` ở thư mục gốc | Thấp | Bổ sung chuẩn UTF-8 + CRLF ngay từ Phase 04 |
