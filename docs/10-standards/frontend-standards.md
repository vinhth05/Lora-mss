# Quy Chuẩn Frontend (Frontend Standards)

**Chủ sở hữu:** Member 05 — `[MEMBER NAME 5]`  
**Ngày cập nhật:** 2026-12-18

---

- **Ngôn ngữ & Framework:** React `19.2.6`, Vite `8.0.12`, Tailwind CSS `3.4.4`, React Router `7.18.0`.
- **Giao tiếp API:** Toàn bộ lời gọi HTTP phải đi qua `src/services/apiClient.js`, không gọi `fetch`/`axios` rải rác trong component.
- **Đặt tên:** Component dùng `PascalCase.jsx`; utility/service dùng `camelCase.js`.
- **Validation:** Kiểm tra dữ liệu form ở phía client trước khi gọi API và hiển thị lỗi trả về từ server rõ ràng.
