# Kiểm Toán Frontend (Frontend Audit)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]` (Review bởi Member 01)  
**Ngày cập nhật:** 2026-12-18

---

## 1. Công nghệ & Phiên bản (`client/package.json`)

- **Core:** `react` `^19.2.6`, `react-dom` `^19.2.6`, `react-router-dom` `^7.18.0`
- **Build:** `vite` `^8.0.12`, `@vitejs/plugin-react` `^6.0.1`, `@vitejs/plugin-basic-ssl` `^2.3.0` (`vite.mobile.config.js` phục vụ HTTPS port `5174` để test camera quét QR trên di động)
- **Styling:** `tailwindcss` `^3.4.4`, `lucide-react` `^0.475.0`
- **Tiện ích:** `axios` `^1.16.1`, `jwt-decode` `^4.0.0`, `socket.io-client` `^4.8.3`, `@zxing/browser` `^0.2.1`, `leaflet` `^1.9.4`, `react-easy-crop` `^6.2.2`
- **Kiểm thử:** `vitest` `^4.1.10`, `@testing-library/react` `^16.3.2`, `jsdom` `^29.1.1`
- **Quản lý State & Form:** Không dùng Redux/Zustand/React Query/Zod; dùng `AuthContext.jsx`, state cục bộ, `queryCache.js` tự viết và HTML5/manual validation.

## 2. Cấu trúc Module (`client/src/features/`)

Hiện có **14 feature modules** và **36 `*Service.js` files**:
- **Tái sử dụng/Đơn giản hóa cho MVP:** `auth`, `catalog`, `facilities`, `scheduling`, `pricing`, `concessions-sales`, `booking`, `payment`, `internal-staff` (chỉ giữ phần quét vé Employee).
- **Hoãn/Loại bỏ khỏi MVP:** `analytics`, `notifications`, `promotion`, `score`, phần HR/Payroll/Manager trong `internal-staff`, `movie-operations` (TMDB/Director registry).

## 3. Vấn đề phát hiện

1. **8 trang không được tham chiếu (Unused Pages):** `EmployeePOSPage.jsx`, `AdminRoomEditPage.jsx`, `AdminFinancePage.jsx`, `AdminPermissionPage.jsx`, `AdminRolePage.jsx`, `AdminUserAuditPage.jsx`, `DirectorRegistryPage.jsx`, `EventRegistryPage.jsx`.
2. **Phân quyền quá phức tạp:** `AppRoutes.jsx` có 4 layout (`MainLayout`, `EmployeeLayout`, `ManagerLayout`, `AdminLayout`) với hàng chục `PermissionRoute` chi tiết. MVP nên gom gọn về 3 vai trò: `CUSTOMER`, `EMPLOYEE`, `ADMIN`.
3. **Kết quả test hiện tại:** `npm test` chạy 141 file test → 140 pass, 1 fail tại `MovieExhibitionPeriodPanel.test.jsx` do ngày test hardcode `2026-08-20` nhỏ hơn thuộc tính `min="2026-12-19"` theo đồng hồ hệ thống.
