# Trạng Thái Dự Án (PROJECT STATUS) — LoraFilm MVP

**Chủ sở hữu tài liệu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18  
**Trạng thái tổng thể:** `PLANNING PACKAGE CREATED — AWAITING PROJECT OWNER APPROVAL`

---

## 1. Tiến độ tổng thể các Phase

| Phase | Tên Phase | Trạng thái | Cổng phê duyệt |
|---|---|---|---|
| **Pre-Phase** | Khởi tạo gói tài liệu lập kế hoạch (`D:\KY8\MSS\Lorafilm`) | **COMPLETED (Draft)** | Chờ Project Owner duyệt |
| **Phase 00** | Source Audit (Kiểm toán mã nguồn gốc bởi 5 thành viên) | `NOT STARTED` | Project Owner duyệt Audit |
| **Phase 01** | Business Requirements (Chốt phạm vi & nghiệp vụ MVP) | `NOT STARTED` | Project Owner duyệt MVP Scope |
| **Phase 02** | System Architecture (Chốt phương án kiến trúc A/B) | `NOT STARTED` | Project Owner duyệt Architecture |
| **Phase 03** | Database & API Design (Chốt ERD & API Contracts) | `NOT STARTED` | 5 thành viên review, Vinh chốt |
| **Phase 04** | Development Foundation Plan (Chuẩn bị repo & môi trường) | `NOT STARTED` | Project Owner duyệt Standards |
| **Phase 05** | Backend Development | `NOT STARTED` | Theo milestone từng service |
| **Phase 06** | Frontend Development | `NOT STARTED` | Theo milestone từng màn hình |
| **Phase 07** | Integration (Tích hợp 11 bước) | `NOT STARTED` | Vinh nghiệm thu tích hợp |
| **Phase 08** | Testing (Unit, API, Integration, E2E) | `NOT STARTED` | QA & Vinh xác nhận |
| **Phase 09** | Stabilization (Sửa lỗi & chuẩn bị Demo) | `NOT STARTED` | Ready for Demo |
| **Phase 10** | MVP Acceptance & Demo | `NOT STARTED` | Nghiệm thu cuối cùng |

---

## 2. Các quyết định đang chờ phê duyệt (`PENDING APPROVAL`)

Xem chi tiết tại [.planning/pending-decisions.md](.planning/pending-decisions.md):
1. **DEC-001:** Lựa chọn kiến trúc mục tiêu (Option A: Simplified Modular Monolith vs Option B: Simplified Microservices).
2. **DEC-002:** Phương thức thanh toán cho MVP (Mock Payment vs VNPay Sandbox).
3. **DEC-003:** Quy chuẩn Encoding & Line Ending (UTF-8 + CRLF).
4. **DEC-004:** Danh tính chính thức của Member 02, 03, 04, 05.
5. **DEC-005:** Phạm vi tính năng hoàn vé / hủy vé (Cancellation & Refund) trong MVP.

---

## 3. Lưu ý triển khai

- Trạng thái mọi backlog item trong [project-backlog.md](docs/11-project-management/project-backlog.md) hiện là `NOT STARTED`.
- Không có bất kỳ mã nguồn ứng dụng nào được tạo ra trong giai đoạn này.
