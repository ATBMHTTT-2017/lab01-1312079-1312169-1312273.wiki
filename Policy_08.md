Giải pháp:
 - Dùng cơ chế bảo mật VPD trên cột, đầu tiên ta tạo view gồm thông tin dự án và thêm thông tin trưởng phòng. Sau đó, viết policy function kiểm tra điều kiện cột thông tin trưởng phòng là trùng với người dùng. Ta đặt policy trên cột SOTIEN, để chỉ hiện SOTIEN khi người dùng là trưởng phòng của phòng phụ trách dự án đó, ngược lại hiện NULL.
- Tạo view chitieu_phongban gồm machitieu, tenchitieu, sotien, duan, truongphong bằng cách join các bảng ChiTieu, DuAn, PhongBan.
- Gán quyền select trên view chitieu_phongban cho role Trưởng phòng:
grant select on chitieu_phongban to truongPhong_role;
- Tạo policy function để thêm điều kiện trưởng phòng = người dùng hiện tại: 
create or replace function xem_sotien(
p_schema varchar2, p_obj varchar2)
return varchar2
as
  user varchar2(100);
begin
  user := sys_context('userenv', 'session_user');
  return 'truongphong = lower('''||user||''')';
end;
- Ta áp dụng policy vào view sử dụng policy function vừa tạo ở trên. Ở đây ta muốn áp dụng trên cột số tiền, nên đặt thuộc tính sec_relevant_cols = ‘SOTIEN’, và sec_relevant_cols_opt là dbms_rls.ALL_ROWS để các dòng không thỏa policy vẫn xuất hiện trong câu truy vấn, nhưng cột tổng tiền hiện NULL:

begin
dbms_rls.add_policy (
  object_schema => 'system',
  object_name => 'chitieu_phongban',
  policy_name => 'xem_sotien_phg',
  function_schema => 'system',
  policy_function => 'xem_sotien',
  sec_relevant_cols => 'SOTIEN', sec_relevant_cols_opt => dbms_rls.ALL_ROWS);
end;
