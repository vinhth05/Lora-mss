# LoraFilm MVP — Không Gian Lập Kế Hoạch Dự Án (PLANNING ONLY)

> [!IMPORTANT]
> **TRẠNG THÁI: CHỈ LẬP KẾ HOẠCH (PLANNING ONLY — NOT STARTED)**  
> Thư mục `D:\KY8\MSS\Lorafilm` chỉ chứa tài liệu quy hoạch, phân tích, thiết kế và quản lý dự án cho phiên bản **LoraFilm MVP**. Không chứa mã nguồn triển khai (Java, React, SQL, Docker). Mã nguồn gốc tại `d:\OJT\New folder\hcm26_cpl_java_05_group3` được giữ nguyên ở chế độ **READ-ONLY**.

**Chủ sở hữu tài liệu:** Member 01 — Trần Hiển Vinh (Team Lead / Solution Architect)  
**Ngày cập nhật:** 2026-12-18  
**Trạng thái hiện tại:** `PLANNING PACKAGE CREATED — AWAITING PROJECT OWNER APPROVAL`

---

## 1. Mục tiêu dự án

Chuyển đổi hệ thống đặt vé xem phim quy mô enterprise **LoraFilm** hiện có thành một phiên bản **MVP hoàn chỉnh, dễ hiểu, dễ triển khai cho nhóm 5 thành viên**, tập trung vào:
1. Luồng nghiệp vụ đặt vé cốt lõi (chọn phim → rạp → suất chiếu → ghế → đồ ăn/combo → thanh toán → vé QR).
2. Tách bạch rõ ràng **Movie Service** và **Food Service** thành hai module/service độc lập (trong mã nguồn gốc, Food đang nằm chung trong `booking-service`).
3. Phân quyền sở hữu rạch ròi cho **5 thành viên** với hợp đồng API và Database minh bạch.
4. Vận hành cơ bản cho **Admin** (quản lý phim, rạp, phòng, ghế, suất chiếu, giá vé, F&B, đơn đặt vé) và **Employee** (quét/xác thực vé QR, chống tái sử dụng vé).

---

## 2. Cấu trúc tài liệu

| Thư mục / Tệp | Nội dung chính |
|---|---|
| [PROJECT_CHARTER.md](PROJECT_CHARTER.md) | Tuyên ngôn dự án, phạm vi MVP, thành viên, mốc phê duyệt |
| [PROJECT_STATUS.md](PROJECT_STATUS.md) | Trạng thái tổng thể các phase và quyết định chờ duyệt |
| [PROJECT_GLOSSARY.md](PROJECT_GLOSSARY.md) | Thuật ngữ nghiệp vụ và kỹ thuật thống nhất |
| [.planning/](.planning/current-phase.md) | Trạng thái phase hiện tại, danh sách quyết định chờ duyệt, quy tắc lập kế hoạch |
| [docs/00-project-overview/](docs/00-project-overview/project-overview.md) | Tổng quan, mục tiêu, phạm vi, các bên liên quan, giả định & ràng buộc |
| [docs/01-source-audit/](docs/01-source-audit/audit-summary.md) | Kiểm toán toàn diện mã nguồn gốc (Backend, Frontend, DB, Integration, Test, Tech Debt) |
| [docs/02-business-analysis/](docs/02-business-analysis/business-requirements.md) | Phân tích nghiệp vụ, phân loại KEEP/SIMPLIFY/DEFER/REMOVE, User Stories, Use Cases |
| [docs/03-system-design/](docs/03-system-design/architecture-options.md) | So sánh 2 phương án kiến trúc, ADR (`PENDING APPROVAL`), ranh giới dịch vụ |
| [docs/04-database-design/](docs/04-database-design/database-strategy.md) | Chiến lược CSDL, ERD, đặc tả Entity, Index, Data Dictionary |
| [docs/05-api-design/](docs/05-api-design/api-overview.md) | Chuẩn API, đặc tả endpoint cho Auth, User, Movie, Food, Booking, Payment, Employee |
| [docs/06-frontend-design/](docs/06-frontend-design/frontend-architecture.md) | Kiến trúc React 19 + Vite 8, Sitemap, Route, Page Spec, Component & UI/UX |
| [docs/07-team-and-work/](docs/07-team-and-work/team-structure.md) | Cơ cấu 5 thành viên, RACI, WBS, Git Flow, Code Review, chống xung đột |
| [docs/08-roadmap-and-phases/](docs/08-roadmap-and-phases/master-roadmap.md) | Lộ trình 11 Phase (Phase 00 – Phase 10) và các cổng phê duyệt |
| [docs/09-testing/](docs/09-testing/test-strategy.md) | Chiến lược kiểm thử Unit, Integration, API, E2E, Acceptance |
| [docs/10-standards/](docs/10-standards/coding-standards.md) | Quy chuẩn lập trình (không Lombok, không Flyway, `application.properties`), Encoding |
| [docs/11-project-management/](docs/11-project-management/project-backlog.md) | Master Backlog (`NOT STARTED`), Risk Register, Decision Log, biểu mẫu |
| [docs/12-members/](docs/12-members/member-01-vinh/MASTER_PROMPT.md) | Hồ sơ trách nhiệm, lộ trình, milestone và `MASTER_PROMPT.md` cho 5 thành viên |
| [docs/13-execution-guides/](docs/13-execution-guides/how-to-start.md) | Hướng dẫn khởi động, lệnh điều phối Phase/Milestone, thứ tự tích hợp |
| [docs/14-acceptance/](docs/14-acceptance/mvp-acceptance-criteria.md) | Tiêu chí nghiệm thu MVP, Definition of Done, kịch bản Demo |
| [docs/PLANNING_VALIDATION_REPORT.md](docs/PLANNING_VALIDATION_REPORT.md) | Báo cáo kiểm tra tính nhất quán 18 điểm của gói tài liệu |

---

## 3. Lưu ý quan trọng

- Mọi quyết định kiến trúc chưa được chốt đều được đánh dấu **`PENDING APPROVAL`** tại [pending-decisions.md](.planning/pending-decisions.md).
- Không thành viên nào được phép bắt đầu lập trình trước khi Project Owner phê duyệt kế hoạch và cấp lệnh `START MEMBER XX PHASE Y` theo [docs/13-execution-guides/phase-execution-rules.md](docs/13-execution-guides/phase-execution-rules.md).
