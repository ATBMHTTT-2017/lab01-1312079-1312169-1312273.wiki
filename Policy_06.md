Giải pháp:
- Tạo view NhanVienBT để lấy thông tin bảng Nhân viên (Tránh không làm việc trực tiếp trên bảng)
- Gán quyền select view vừa tạo cho role NhanVien:
grant select on NhanVienBT to nhanVien_role;

- Tạo policy function để thêm điều kiện mã phòng = mã phòng người dùng hiện tại:
create or replace function nvbinhthuong_function(p_schema varchar2, p_obj varchar2)
Return varchar2
As
user varchar2(100);
Begin
  user := SYS_CONTEXT('userenv', 'SESSION_USER');
  return 'maPhong = (select maPhong from NhanVien where maNV = ' || q'[']' || user || q'[']';
  end if;
End;

- Ta áp dụng policy vào view sử dụng policy function vừa tạo ở trên. Ở đây ta muốn áp dụng trên cột số tiền, nên đặt thuộc tính sec_relevant_cols = ‘luong’, và sec_relevant_cols_opt là dbms_rls.ALL_ROWS để các dòng không thỏa policy vẫn xuất hiện trong câu truy vấn, nhưng cột tổng tiền hiện NULL:

begin
dbms_rls.add_policy (object_schema => 'sys',
                    object_name => 'sys.NhanVien',
                    policy_name => 'nvbinhthuong_policy',
                    function_schema => 'sys',
                    policy_function => 'nvbinhthuong_function',
                    sec_relevant_cols => 'luong',
                    sec_relevant_cols_opt => dbms_rls.ALL_ROWS);
end;
