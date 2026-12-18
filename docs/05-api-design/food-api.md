# Đặc Tả Food API (`food-service`)

**Chủ sở hữu:** Member 03 — `[MEMBER NAME 3]`  
**Ngày cập nhật:** 2026-12-18

---

## 1. Public / Customer APIs
| Method | Endpoint | Mô tả |
|---|---|---|
| `GET` | `/api/foods/categories` | Danh sách danh mục đồ ăn / đồ uống |
| `GET` | `/api/foods/items` | Danh sách sản phẩm còn hàng (`available=true`) |
| `GET` | `/api/foods/combos` | Danh sách combo đang mở bán (kèm chi tiết sản phẩm bên trong) |

## 2. Admin APIs (`ADMIN`)
| Method | Endpoint | Mô tả |
|---|---|---|
| `POST/PUT/DELETE` | `/api/admin/foods/categories/**` | CRUD danh mục F&B |
| `POST/PUT/DELETE` | `/api/admin/foods/items/**` | CRUD sản phẩm, giá bán, tồn kho, trạng thái |
| `POST/PUT/DELETE` | `/api/admin/foods/combos/**` | CRUD combo và danh sách món thành phần |

## 3. Internal APIs (Cho `booking-service`)
| Method | Endpoint | Mô tả |
|---|---|---|
| `POST` | `/internal/foods/validate-and-calculate` | Kiểm tra tồn kho & trả về tên + đơn giá chuẩn của các món/combo |
| `POST` | `/internal/foods/deduct-stock` | Trừ tồn kho khi thanh toán Booking thành công |
| `POST` | `/internal/foods/restore-stock` | Hoàn tồn kho nếu đơn bị hủy/lỗi sau bước trừ kho |
