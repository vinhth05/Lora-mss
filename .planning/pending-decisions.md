# Danh Sách Quyết Định Chờ Phê Duyệt (Pending Decisions)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

| ID | Chủ đề | Các phương án | Khuyến nghị | Trạng thái | Tài liệu tham chiếu |
|---|---|---|---|---|---|
| **DEC-001** | Kiến trúc hệ thống MVP | **Option A:** Simplified Modular Monolith (1 app Spring Boot, tách package/DB logic rõ ràng)<br>**Option B:** Simplified Microservices (giữ `api-gateway`, `auth`, `user`, `movie`, tách mới `food`, `booking`, `payment`; bỏ Eureka, Kafka, Redis phức tạp) | **Option B** nếu môn học (MSS) yêu cầu kiến trúc microservices đa dịch vụ; **Option A** nếu ưu tiên tốc độ ra mắt và giảm chi phí vận hành cho 5 người | `PENDING APPROVAL` | [architecture-options.md](../docs/03-system-design/architecture-options.md) |
| **DEC-002** | Phương thức thanh toán MVP | **P1:** Mock Payment (tạo giao dịch giả lập thành công/thất bại ngay trong `payment-service`)<br>**P2:** VNPay Sandbox<br>**P3:** Cổng thanh toán thật | **P1 (Mock Payment)** cho MVP; để VNPay Sandbox ở mức mở rộng (`DEFER`) | `PENDING APPROVAL` | [payment-api.md](../docs/05-api-design/payment-api.md) |
| **DEC-003** | Quy chuẩn Encoding & Line Ending | UTF-8 cho toàn bộ mã nguồn & tài liệu; giữ CRLF trên Windows (theo thực tế 100% file `.java` gốc) | **UTF-8 + CRLF** (kèm `.editorconfig` chuẩn hóa khi khởi tạo repo mới) | `PENDING APPROVAL` | [encoding-and-codepage.md](../docs/10-standards/encoding-and-codepage.md) |
| **DEC-004** | Danh tính Member 02–05 | Cập nhật tên thật vào hệ thống tài liệu và `MASTER_PROMPT.md` | Project Owner cung cấp tên 4 thành viên còn lại | `PENDING APPROVAL` | [team-structure.md](../docs/07-team-and-work/team-structure.md) |
| **DEC-005** | Chính sách hủy vé & hoàn tiền MVP | **C1:** Chỉ cho hủy đơn `PENDING` (chưa thanh toán); đơn `CONFIRMED` không hoàn tiền trong MVP<br>**C2:** Cho phép hủy & hoàn tiền giả lập | **C1** để giữ MVP gọn nhẹ, tránh phức tạp hóa đối soát hoàn tiền | `PENDING APPROVAL` | [business-rules.md](../docs/02-business-analysis/business-rules.md) |
