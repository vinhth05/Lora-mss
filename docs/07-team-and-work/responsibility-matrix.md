# Ma Trận Trách Nhiệm (Responsibility Matrix — RACI)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

*(R = Responsible / Thực hiện, A = Accountable / Chịu trách nhiệm cuối, C = Consulted / Tham vấn, I = Informed / Thông báo)*

| Công việc / Module | M01 (Vinh) | M02 (Movie) | M03 (Food) | M04 (Booking/Pay) | M05 (FE/QA) |
|---|---|---|---|---|---|
| Kiến trúc, Standards, API Gateway | **R, A** | C | C | C | C |
| Auth Service & User Service | **R, A** | I | I | C | C |
| Movie Service & `movie_db` | A (Review) | **R** | I | C | C |
| Food Service & `food_db` | A (Review) | I | **R** | C | C |
| Booking, Payment & Employee API | A (Review) | C | C | **R** | C |
| React Frontend & E2E Testing | A (Review) | C | C | C | **R** |
| Tích hợp hệ thống & Nghiệm thu | **R, A** | R | R | R | R |
