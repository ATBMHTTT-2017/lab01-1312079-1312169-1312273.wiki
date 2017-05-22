Giải pháp: 
- Tạo view ThongTinDuAn bằng cách kết bảng DuAn, ChiNhanh, PhongBan, NhanVien, ChiTieu. Select các thuộc tính mã, tên dự án, kinh phí, tên phòng chủ trì, tên chi nhánh chủ trì, tên trưởng dự án, và tổng chi tiêu bằng cách sum(CT.soTien) nhóm theo mã dự án.
create or replace view thongTinDuAn
as (select DA.maDA, DA.tenDA, DA.kinhPhi, PB.tenPhong as TenPhongChuTri, 
    CN.tenCN tenChiNhanhChuTri, NV.hoTen as tenTruongDuAn, 
    sum (CT.soTien) as TongChiTieu
    from DuAn DA, ChiNhanh CN, PhongBan PB, NhanVien NV, ChiTieu CT
    where DA.phongChuTri = PB.maPhong and PB.chiNhanh = CN .maCN
    group by DA.maDA, DA.tenDA, DA.kinhPhi, PB.tenPhong, CN.tenCN,  NV.hoTen
    );

- Gán quyền select trên view thongTinDuAn cho role giám đốc:
grant select on thongTinDuAnto giamDoc_role;