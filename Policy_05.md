Giải pháp:
- Tạo store procedure sp_capnhatphongban với đầu vào là thuộc tính mới của dòng dữ liệu trong table PhongBan muốn update.
  Lấy user đang đăng nhập hệ thống.
  Kiểm tra nếu p_truongPhong nhập vào SP là rỗng thì chuyển xuống exp.
  Kiểm tra user là system thì update tenPhong = p_TenPhong, truongPhong = p_TruongPhong, ngayNhanChuc = to_date(p_NgayNhanChuc, 'DD/MM/YYYY'), soNhanVien = p_SoNhanVien, chiNhanh = p_ChiNhanh
  Kiểm tra user này là p_truongPhong thì update tenPhong = p_TenPhong, ngayNhanChuc = to_date(p_NgayNhanChuc, 'DD/MM/YYYY'), soNhanVien = p_SoNhanVien, chiNhanh = p_ChiNhanh
  Ngược lại update tenPhong = p_TenPhong, truongPhong = p_TruongPhong, ngayNhanChuc = to_date(p_NgayNhanChuc, 'DD/MM/YYYY'), soNhanVien = p_SoNhanVien
  Exp: Nếu p_truongPhong rỗng thì báo lỗi Khong duoc phep thuc hien!
  Nếu user không nằm trong các trường hợp trên thì báo Lỗi

create or replace PROCEDURE sp_capnhatphongban 
    ( p_MaPhong in nchar := 10, p_TenPhong in nvarchar2 := 100, p_TruongPhong in nchar := 10, p_NgayNhanChuc in date, p_SoNhanVien in int, p_ChiNhanh in nchar := 10,p_Error out varchar2)
IS
  user_exp Exception;
  tam varchar2(100);
BEGIN
    select user into tam from dual;
    if (p_TruongPhong = '') then
        raise user_exp;
    end if;
    if (tam = 'SYSTEM') then
        UPDATE PhongBan
        set tenPhong = p_TenPhong, truongPhong = p_TruongPhong, ngayNhanChuc = to_date(p_NgayNhanChuc, 'DD/MM/YYYY'), soNhanVien = p_SoNhanVien, chiNhanh = p_ChiNhanh
        where maPhong = p_MaPhong ;
    elsif (tam = p_TruongPhong ) then
        UPDATE PhongBan
        SET tenPhong = p_TenPhong, ngayNhanChuc = to_date(p_NgayNhanChuc, 'DD/MM/YYYY'), soNhanVien = p_SoNhanVien, chiNhanh = p_ChiNhanh
        WHERE maPhong = p_MaPhong ;
....

- Gán quyền thực thi sp_capnhatphongban cho role Trưởng phòng và role Trưởng chi nhánh
grant execute on sp_capnhatphongban to truongPhong_role, truongChiNhanh_role;
