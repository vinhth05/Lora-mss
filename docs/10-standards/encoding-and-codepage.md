# Quy Chuẩn Encoding Và Codepage (Encoding & Codepage)

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18  
**Trạng thái:** **`PENDING APPROVAL`** (DEC-003)

---

## 1. Kết quả kiểm toán thực tế từ mã nguồn gốc

Qua kiểm tra trực tiếp `d:\OJT\New folder\hcm26_cpl_java_05_group3`:
- **`.editorconfig` và `.gitattributes`:** **Không tồn tại** ở thư mục gốc.
- **`pom.xml`:** Không khai báo tường minh `<project.build.sourceEncoding>`, nhưng kế thừa mặc định `UTF-8` từ `spring-boot-starter-parent:3.3.5`.
- **Line Ending thực tế:** 100% file `.java` ở các service cốt lõi (`eureka-server`, `api-gateway`, `auth`, `user`, `movie`, `booking`, `payment`) đều sử dụng **CRLF (`\r\n`)** (0 file LF-only).
- **Chú thích tiếng Việt:** Xuất hiện phổ biến với bảng mã UTF-8 có dấu trong `api-gateway` (2/13 file), `auth-service` (64/291), `user-service` (17/187), `movie-service` (115/649), `booking-service` (53/339), `payment-service` (28/156).
- **Frontend (`client/`):** Sử dụng UTF-8 chuẩn cho React/Vite.

## 2. Khuyến nghị cho dự án LoraFilm MVP (`PENDING APPROVAL`)

1. **Charset / Encoding:** Chuẩn hóa **UTF-8** (không BOM) cho toàn bộ file `.java`, `.jsx`, `.js`, `.properties`, `.sql` và `.md`.
2. **Line Ending:** Bảo toàn **CRLF** trên Windows (tạo `.editorconfig` với `charset = utf-8` và `end_of_line = crlf` khi khởi tạo repo triển khai ở Phase 04).
3. **Maven:** Khai báo tường minh `<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>` trong `pom.xml`.
