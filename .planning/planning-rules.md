# Quy Tắc Lập Kế Hoạch (Planning Rules)

1. **READ-ONLY Source:** Không bao giờ chỉnh sửa, xóa, đổi tên, format lại hoặc commit vào mã nguồn gốc `d:\OJT\New folder\hcm26_cpl_java_05_group3`.
2. **PLANNING ONLY Destination:** Thư mục `D:\KY8\MSS\Lorafilm` chỉ chứa tài liệu Markdown (`.md`). Tuyệt đối không tạo file `.java`, `.jsx`, `.ts`, `.sql`, `Dockerfile`, `pom.xml`, `package.json`.
3. **Ngôn ngữ:** Toàn bộ văn bản giải thích viết bằng **tiếng Việt**; giữ nguyên **tiếng Anh** cho tên class, package, API path, bảng DB, thuật ngữ kỹ thuật chuẩn.
4. **Trung thực dữ liệu:** Mọi đường dẫn, tên bảng, tên service, phiên bản thư viện phải trích xuất từ mã nguồn thực tế. Nếu chưa thể xác minh, ghi rõ `NOT VERIFIED — REQUIRES CONFIRMATION`.
5. **Tách biệt Movie & Food:** Mọi thiết kế kiến trúc, DB và API phải đảm bảo `Food Service` độc lập hoàn toàn với `Movie Service` và `Booking Service` không truy cập trực tiếp DB của `Movie` hay `Food`.
6. **Kiểm soát pha:** Không tự động chuyển sang code hoặc phase tiếp theo khi chưa có phê duyệt chính thức từ Project Owner.
