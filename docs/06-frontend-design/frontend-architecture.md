# Kiến Trúc Frontend (Frontend Architecture)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

## 1. Ngăn xếp công nghệ (Baseline từ mã nguồn gốc)
- **Framework:** React `19.2.6` + Vite `8.0.12`
- **Routing:** `react-router-dom` `7.18.0` (Lazy loading theo từng page)
- **Styling:** Tailwind CSS `3.4.4` + `lucide-react`
- **HTTP & Auth:** `axios` (`apiClient.js` tự động gắn Bearer JWT và refresh token), `jwt-decode`
- **QR Scanner:** `@zxing/browser` (dùng cho màn hình Employee soát vé)
- **Testing:** `vitest` + `@testing-library/react`

## 2. Cấu trúc thư mục MVP đề xuất (`src/`)
```text
src/
├── components/common/   # Button, Modal, Spinner, ProtectedRoute, RoleRoute
├── components/layout/   # MainLayout, AdminLayout, EmployeeLayout
├── contexts/            # AuthContext.jsx
├── features/
│   ├── auth/            # Login, Register, Profile
│   ├── movies/          # Home, MovieList, MovieDetail, ShowtimeSelect
│   ├── booking/         # SeatSelection, FoodSelection, Checkout, TicketQR, History
│   ├── payment/         # MockPaymentPage, PaymentResult
│   ├── employee/        # TicketScannerPage, ScanHistory
│   └── admin/           # Dashboard, Movies, Cinemas, Auditoriums, Showtimes, Foods, Bookings
├── routes/              # AppRoutes.jsx
└── services/            # apiClient.js + các service theo domain
```
