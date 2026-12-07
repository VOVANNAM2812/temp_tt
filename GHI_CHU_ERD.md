# Đối chiếu ERD với SQL

Nguồn đối chiếu duy nhất trong repository là `Database_goc_9_bang.sql`; không có mã ứng dụng hay migration để kiểm tra thêm. `ERD_Database_da_chon.drawio` có hai trang: tổng quan và đầy đủ cột. Hai tệp PNG tương ứng là bản xem nhanh. Sơ đồ mô tả cấu trúc SQL hiện tại, không tự bổ sung quan hệ hoặc quy tắc nghiệp vụ.

## Quan hệ và lực lượng

| Bảng được tham chiếu | Bảng chứa khóa ngoại | Số bản ghi được phép |
|---|---|---|
| `danh_muc` | `san_pham.ma_danh_muc` | Mỗi sản phẩm có đúng 1 danh mục; mỗi danh mục có 0..N sản phẩm. |
| `san_pham` | `san_pham_khuyen_mai.ma_san_pham` | Mỗi dòng liên kết có đúng 1 sản phẩm; mỗi sản phẩm có 0..N dòng liên kết. |
| `khuyen_mai` | `san_pham_khuyen_mai.ma_khuyen_mai` | Mỗi dòng liên kết có đúng 1 khuyến mãi; mỗi khuyến mãi có 0..N dòng liên kết. |
| `khach_hang` | `don_hang.ma_khach_hang` | Mỗi đơn có 0..1 khách hàng vì khóa ngoại cho phép NULL; mỗi khách hàng có 0..N đơn. |
| `don_hang` | `chi_tiet_don_hang.ma_don_hang` | Mỗi dòng chi tiết thuộc đúng 1 đơn; mỗi đơn có 0..N dòng chi tiết theo SQL. |
| `san_pham` | `chi_tiet_don_hang.ma_san_pham` | Mỗi dòng chi tiết tham chiếu đúng 1 sản phẩm; mỗi sản phẩm có 0..N dòng chi tiết. |

`san_pham_khuyen_mai` và `chi_tiet_don_hang` có khóa chính **ghép**, lần lượt là `(ma_san_pham, ma_khuyen_mai)` và `(ma_don_hang, ma_san_pham)`. Vì vậy cùng một cặp không thể xuất hiện hai lần; mỗi cột riêng lẻ không phải khóa chính độc lập. Hai bảng này biểu diễn quan hệ nhiều–nhiều giữa sản phẩm và khuyến mãi, giữa đơn hàng và sản phẩm.

`xac_thuc_otp` và `quan_tri_vien` không có khóa ngoại được khai báo. Số điện thoại trùng với `khach_hang` không tự tạo quan hệ FK; OTP có thể tồn tại trước hồ sơ khách. SQL cũng không có cột lưu quản trị viên xử lý đơn. Không thể suy ra từ SQL rằng một đơn bắt buộc phải có ít nhất một dòng chi tiết, hay việc `ma_khach_hang` là NULL chỉ xảy ra với khách vãng lai.

## Các ràng buộc không vẽ hết trên ERD

- Các cột được đánh dấu `NULL` ở trang chi tiết cho phép giá trị NULL; các cột còn lại là NOT NULL (kể cả các cột thuộc khóa chính).
- Các khóa chính tự tăng: `danh_muc.ma_danh_muc`, `san_pham.ma_san_pham`, `khuyen_mai.ma_khuyen_mai`, `khach_hang.ma_khach_hang`, `quan_tri_vien.ma_quan_tri_vien`, `don_hang.ma_don_hang`.
- Các cột UNIQUE ngoài khóa chính: `danh_muc.ten_danh_muc`, `khach_hang.so_dien_thoai`, `xac_thuc_otp.ma_yeu_cau`, `quan_tri_vien.ten_dang_nhap`, `don_hang.ma_tra_cuu`.
- Giá trị mặc định: `san_pham.so_luong_ton = 0`, `san_pham.hien_thi = 1`, `xac_thuc_otp.so_lan_thu = 0`, `quan_tri_vien.dang_hoat_dong = 1`, `quan_tri_vien.ngay_tao = CURRENT_TIMESTAMP`, `don_hang.phi_giao_hang = 0`, `don_hang.trang_thai = 'cho_xac_nhan'`, `don_hang.ngay_dat = CURRENT_TIMESTAMP`.
- SQL khai báo các CHECK cho giá, số lượng, giá trị cờ, định dạng số điện thoại, thời gian OTP, tên đăng nhập, khuyến mãi và trạng thái đơn. Cụ thể, đơn `hoan_tat` phải có `thu_cod_luc`; SQL không bắt buộc các trạng thái khác phải có hoặc không có giá trị này. Xem SQL để biết chính xác tất cả biểu thức, charset và collation; khả năng thực thi CHECK phụ thuộc phiên bản hệ quản trị.
- Các khóa ngoại không khai báo `ON DELETE` / `ON UPDATE` riêng. Không suy diễn có xóa dây chuyền từ sơ đồ.
