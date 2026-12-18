# Chiến Lược Nhánh Git (Branch Strategy)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

1. **Nhánh chính:**
   - `main`: Luôn ở trạng thái chạy ổn định, chỉ merge từ `develop` sau khi pass kiểm thử tích hợp.
   - `develop`: Nhánh tích hợp chung của 5 thành viên.
2. **Nhánh thành viên (Branch Isolation):** Mỗi thành viên (hoặc AI agent của thành viên đó) chỉ làm việc trên nhánh riêng:
   - `feat/m01-auth-user-gateway` (Member 01)
   - `feat/m02-movie-service` (Member 02)
   - `feat/m03-food-service` (Member 03)
   - `feat/m04-booking-payment` (Member 04)
   - `feat/m05-frontend-qa` (Member 05)
3. **Thứ tự Merge vào `develop`:**
   `Member 01 (Foundation/Auth/User)` → `Member 02 (Movie)` & `Member 03 (Food)` → `Member 04 (Booking/Payment)` → `Member 05 (Frontend/QA)`.
4. **Quy tắc chống xung đột AI Agent:** Không bao giờ để hai thành viên (hoặc hai AI agent) cùng sửa một file/module trong cùng thời điểm. File dùng chung (`README`, `docs/`, root config) do **Member 01** quản lý.
