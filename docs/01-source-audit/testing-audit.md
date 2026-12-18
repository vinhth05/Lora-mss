# Kiểm Toán Kiểm Thử (Testing Audit)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

## 1. Thống kê test hiện có trong mã nguồn gốc

| Thành phần | Số lượng file test | Công cụ | Ghi chú |
|---|---|---|---|
| `eureka-server` | 0 | — | Không có test |
| `api-gateway` | 6 | JUnit 5 / WebFluxTest | Test routing & filter |
| `auth-service` | 16 | JUnit 5 / Mockito / SpringBootTest | Test auth, JWT, OTP |
| `user-service` | 16 | JUnit 5 / Mockito | Test user, employee, payroll |
| `movie-service` | 128 | JUnit 5 / Mockito | Nhiều nhất, bao gồm cả auto-schedule & TMDB |
| `booking-service` | 37 | JUnit 5 / Mockito | Test booking, seat reservation, food, ticket scan |
| `payment-service` | 23 | JUnit 5 / Mockito | Test payment, mock callback, refund |
| `notification` / `promotion` / `score` / `analytics` | 15 + 19 + 11 + 12 = 57 | JUnit 5 | Không thuộc phạm vi MVP |
| `client/` (Frontend) | 141 (`*.test.*`) | Vitest 4.1.10 + Testing Library | Thực thi thực tế: **140 pass, 1 fail** (`MovieExhibitionPeriodPanel.test.jsx` do ràng buộc ngày `min="2026-12-19"`) |

## 2. Nhận xét

- Hệ thống gốc có độ phủ unit test tốt ở các service cốt lõi, đặc biệt là `booking-service` và `movie-service`.
- Chưa có bộ kiểm thử E2E tự động (Playwright/Cypress) tích hợp toàn luồng Frontend ↔ Backend.
- Trong MVP, cần tập trung viết test cho các quy tắc nghiệp vụ cốt lõi: giữ ghế chống trùng, tính tổng tiền (vé + đồ ăn), xác thực thanh toán, chống quét trùng vé QR.
