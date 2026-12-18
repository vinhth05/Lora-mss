# Quy Tắc Thực Thi Phase (Phase Execution Rules)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

1. **Một lệnh — Một phạm vi:** AI chỉ được phép thực hiện đúng Phase hoặc Milestone được nêu trong lệnh.
2. **Không tự động nhảy bước:** Một lệnh `START` không bao giờ tự động cấp quyền cho Phase/Milestone tiếp theo.
3. **Cổng dừng bắt buộc (Hard Stop):** Sau khi hoàn tất đầu ra và test của Phase/Milestone, AI bắt buộc phải dừng lại, gửi báo cáo và chờ lệnh `APPROVE`.
4. **Bảo vệ mã nguồn gốc:** Mọi thao tác đọc tham khảo trên `d:\OJT\New folder\hcm26_cpl_java_05_group3` đều phải ở chế độ chỉ đọc (READ-ONLY).
