# Hệ thống quản lý kho điện thoại

## 1. Giới thiệu
**Tên dự án:** Hệ thống quản lý kho điện thoại  
**Mục đích:** Quản lý sản phẩm, kho, phiếu nhập/xuất, khách hàng, nhà cung cấp và nhân viên.  
**Kiến trúc:** MVC (Model-View-Controller)  
**Công nghệ:**  
- Frontend: **ReactJS, Axios**  
- Backend: **Node.js, Express.js, Sequelize**  
- Database: **MySQL**  
- Công cụ hỗ trợ: **Postman, Git/GitHub, Visual Studio Code**  

Hệ thống giúp quản lý kho điện thoại một cách khoa học, tối ưu hóa việc theo dõi và kiểm soát số lượng sản phẩm.

---

## 2. Chức năng chính
1. **Quản lý người dùng & phân quyền:** Đăng nhập, đổi mật khẩu, khôi phục mật khẩu, quản lý tài khoản và vai trò.  
2. **Quản lý sản phẩm:** Thêm, sửa, xóa, cập nhật sản phẩm, cấu hình RAM/ROM/màu sắc, xuất xứ, hệ điều hành, thương hiệu.  
3. **Quản lý kho:** Quản lý khu vực kho, nhập/xuất hàng, theo dõi tồn kho, chuyển kho.  
4. **Quản lý phiếu nhập/xuất:** Tạo phiếu nhập/xuất, kiểm soát số lượng, duyệt hàng chờ.  
5. **Quản lý khách hàng & nhà cung cấp:** Thêm, sửa, ẩn/hiện, tìm kiếm và quản lý giao dịch.  
6. **Báo cáo & thống kê:** Doanh thu, nhập/xuất, khách hàng, nhà cung cấp theo năm/tháng/ngày, xuất Excel.  

---

## 3. Cài đặt
### Backend
1. Cài Node.js và npm.  
2. Chạy `npm install` trong thư mục backend.  
3. Tạo cơ sở dữ liệu MySQL và import schema.  
4. Cấu hình kết nối database trong file cấu hình.  
5. Chạy server: `npm start`.  

### Frontend
1. Chạy `npm install` trong thư mục frontend.  
2. Chạy ứng dụng: `npm start`.  
3. Truy cập `http://localhost:3000`.  

---

## 4. Cấu trúc thư mục
- **backend/**: Server, API, model, controller.  
- **frontend/**: React components, pages, services (Axios).  
- **database/**: Schema, dữ liệu mẫu.  

---

## 5. API
Các endpoint chính:  
- `/api/products` – Quản lý sản phẩm  
- `/api/orders` – Quản lý phiếu nhập/xuất  
- `/api/customers` – Quản lý khách hàng  
- `/api/suppliers` – Quản lý nhà cung cấp  
- `/api/users` – Quản lý tài khoản & nhân viên  

Sử dụng **Postman** để kiểm thử.  

---

## 6. Test
### 6.1 Mục tiêu
- Đảm bảo hệ thống hoạt động đúng theo yêu cầu.  
- Kiểm tra chính xác các chức năng quan trọng: cập nhật kho, quản lý người dùng, báo cáo.  
- Đánh giá hiệu năng theo vai trò người dùng.  

### 6.2 Phạm vi
- Hệ thống: đăng nhập, phân quyền, quản lý người dùng.  
- Sản phẩm & kho: thêm/sửa/xóa, nhập/xuất, báo cáo tồn kho.  
- Khách hàng & nhà cung cấp: thêm/sửa/ẩn/hiện, tra cứu.  
- Báo cáo: thống kê nhập/xuất, doanh thu.  

### 6.3 Test Case mẫu
| STT | Chức năng | Mô tả | Dữ liệu | Kết quả mong đợi | Ưu tiên |
|-----|-----------|-------|--------|-----------------|---------|
| 1 | Đăng nhập | Đăng nhập với thông tin hợp lệ | admin / password123 | Đăng nhập thành công | Cao |
| 2 | Đổi mật khẩu | Mật khẩu mới không hợp lệ | 123 | Hiển thị lỗi: "Mật khẩu phải ít nhất 8 ký tự..." | Trung bình |
| 3 | Thêm sản phẩm | Thêm sản phẩm mới | Tên: Điện thoại X, SL:10, Giá: 5tr | Lưu thành công, hiển thị danh sách | Cao |
| 4 | Tạo phiếu nhập | Lập phiếu nhập hàng | NCC: Asus, mã phiên bản:3, SL:5 | Phiếu lưu, số lượng kho cập nhật | Cao |
| 5 | Tạo phiếu xuất | Xuất vượt tồn kho | SL tồn:10, yêu cầu:15 | Lỗi: "Không đủ số lượng" | Cao |
| 6 | Quản lý nhà cung cấp / người dùng | Thêm/Sửa/Ẩn/Hiện thông tin | Thông tin hợp lệ / thiếu dữ liệu | Thành công / lỗi hiển thị | Trung – Cao |

### 6.4 Giao diện kết quả
#### Trang chủ
[![Trang chủ](hinhanh/TrangChu.png)](hinhanh/TrangChu.png)

#### Phiếu nhập
[![Phiếu nhập](hinhanh/PhieuNhap.png)](hinhanh/PhieuNhap.png)

#### Phiếu xuất
[![Phiếu xuất](hinhanh/PhieuXuat.png)](hinhanh/PhieuXuat.png)

#### Khách hàng
[![Khách hàng](hinhanh/KhachHang.png)](hinhanh/KhachHang.png)

#### Nhà cung cấp
[![Nhà cung cấp](hinhanh/NhaCC.png)](hinhanh/NhaCC.png)

#### Sản phẩm
[![Sản phẩm](hinhanh/SanPham.png)](hinhanh/SanPham.png)

#### Kho
[![Kho](hinhanh/KhuVucKho.png)](hinhanh/KhuVucKho.png)

#### Tài khoản & Phân quyền
[![Tài khoản](hinhanh/QuanLyTK.png)](hinhanh/QuanLyTK.png)

#### Thống kê & Báo cáo
[![Thống kê tổng quan](hinhanh/TKTongQuan.png)](hinhanh/TKTongQuan.png)

---

## 7. Hướng phát triển
### 7.1 Ưu điểm hiện tại
- Quản lý khoa học, chính xác.  
- Tự động hóa cao, giảm sai sót nhập liệu.  
- Giao diện thân thiện, dễ sử dụng.  
- Kiến trúc mở rộng, dễ nâng cấp.  
- Báo cáo & thống kê hiệu quả.  

### 7.2 Hạn chế
- Chưa tối ưu xử lý dữ liệu lớn.  
- Phụ thuộc vào cơ sở hạ tầng.  
- Giao diện chưa thân thiện với di động.  
- Bảo mật cơ bản, cần nâng cao.  

### 7.3 Hướng phát triển
- Tối ưu backend & cơ sở dữ liệu.  
- Xây dựng ứng dụng di động iOS/Android.  
- Tích hợp AI/ML dự đoán nhập/xuất, phân tích bán hàng.  
- Cải thiện bảo mật: mã hóa, 2FA, quản lý quyền chặt chẽ.  
- Hỗ trợ đa ngôn ngữ.  
- Kết nối ERP hoặc nền tảng thương mại điện tử.  
- Phân tích Big Data cho kho và giao dịch.

