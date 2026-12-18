# Yêu Cầu Chức Năng (Functional Requirements) — LoraFilm MVP

**Chủ sở hữu:** Member 01 — Trần Hiển Vinh  
**Ngày cập nhật:** 2026-12-18

---

## 1. Phân hệ Customer
- **FR-CUS-01:** Đăng ký tài khoản mới và đăng nhập bằng email/mật khẩu, nhận JWT.
- **FR-CUS-02:** Xem và cập nhật thông tin cá nhân cơ bản.
- **FR-CUS-03:** Xem danh sách phim (đang chiếu/sắp chiếu), tìm kiếm theo tên, lọc theo thể loại.
- **FR-CUS-04:** Xem chi tiết phim (mô tả, thời lượng, thể loại, poster/trailer) và danh sách rạp/suất chiếu.
- **FR-CUS-05:** Xem sơ đồ ghế của phòng chiếu theo suất chiếu (trạng thái trống/đã giữ/đã bán).
- **FR-CUS-06:** Chọn ghế và chọn thêm đồ ăn, đồ uống, combo từ Food Service.
- **FR-CUS-07:** Thực hiện Checkout (tính tổng tiền vé + F&B), thanh toán và xem kết quả.
- **FR-CUS-08:** Xem vé QR và lịch sử các đơn đặt vé của bản thân.

## 2. Phân hệ Admin
- **FR-ADM-01:** Đăng nhập bằng tài khoản `ADMIN`.
- **FR-ADM-02:** Quản lý Phim và Thể loại (CRUD).
- **FR-ADM-03:** Quản lý Rạp, Phòng chiếu và Sơ đồ ghế (CRUD).
- **FR-ADM-04:** Quản lý Suất chiếu và Giá vé cơ bản.
- **FR-ADM-05:** Quản lý Danh mục F&B, Sản phẩm đồ ăn/uống, Combo, Giá và Tồn kho cơ bản.
- **FR-ADM-06:** Xem danh sách đơn đặt vé và thống kê tổng quan cơ bản trên Dashboard (số vé, doanh thu cơ bản).

## 3. Phân hệ Employee
- **FR-EMP-01:** Đăng nhập bằng tài khoản `EMPLOYEE`.
- **FR-EMP-02:** Quét mã QR (camera hoặc nhập mã vé) để kiểm tra tính hợp lệ của vé.
- **FR-EMP-03:** Xác nhận soát vé (đánh dấu đã sử dụng) và từ chối vé đã sử dụng hoặc không hợp lệ.
