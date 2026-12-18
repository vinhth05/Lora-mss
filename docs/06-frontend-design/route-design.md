# Thiết Kế Định Tuyến (Route Design)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

| Route Path | Layout | Quyền truy cập | Trang tương ứng |
|---|---|---|---|
| `/` | `MainLayout` | Public | `HomePage` |
| `/login`, `/register` | `MainLayout` | Public | `LoginPage`, `RegisterPage` |
| `/movies`, `/movies/:movieId` | `MainLayout` | Public | `MovieListPage`, `MovieDetailPage` |
| `/profile` | `MainLayout` | `ProtectedRoute` | `ProfilePage` |
| `/booking/seats/:showtimeId` | `MainLayout` | `ProtectedRoute` | `SeatSelectionPage` |
| `/booking/foods` | `MainLayout` | `ProtectedRoute` | `FoodSelectionPage` |
| `/booking/checkout` | `MainLayout` | `ProtectedRoute` | `CheckoutPage` |
| `/payments/mock/:paymentId` | `MainLayout` | `ProtectedRoute` | `MockPaymentPage` |
| `/bookings/result/:bookingId` | `MainLayout` | `ProtectedRoute` | `BookingResultPage` |
| `/bookings/history` | `MainLayout` | `ProtectedRoute` | `BookingHistoryPage` |
| `/employee/scan` | `EmployeeLayout` | `RoleRoute(['EMPLOYEE','ADMIN'])` | `EmployeeTicketScanPage` |
| `/admin` | `AdminLayout` | `RoleRoute(['ADMIN'])` | `AdminDashboardPage` |
| `/admin/movies`, `/admin/genres` | `AdminLayout` | `RoleRoute(['ADMIN'])` | `AdminMoviesPage`, `AdminGenresPage` |
| `/admin/cinemas`, `/admin/auditoriums/:id/seats` | `AdminLayout` | `RoleRoute(['ADMIN'])` | `AdminCinemasPage`, `AdminAuditoriumsPage` |
| `/admin/showtimes` | `AdminLayout` | `RoleRoute(['ADMIN'])` | `AdminShowtimesPage` |
| `/admin/foods` | `AdminLayout` | `RoleRoute(['ADMIN'])` | `AdminFoodsPage` |
| `/admin/bookings` | `AdminLayout` | `RoleRoute(['ADMIN'])` | `AdminBookingsPage` |
