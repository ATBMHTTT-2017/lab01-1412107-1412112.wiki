## 1. Tạo tài khoản cho các nhân viên
Dùng câu lệnh sau để tạo tài khoản cho các nhân viên trong cơ sở dữ liệu.  
`create user <user name> identified by <password>;`  
  
Cụ thể đã áp dụng trong bài tập này:  
  
### Tài khoản cho giám đốc:  
create user NV000 identified by 000;  
  
### Tài khoản cho trưởng chi nhánh:  
create user NV101 identified by 101;  
create user NV201 identified by 201;  
create user NV301 identified by 301;  
create user NV401 identified by 401;  
create user NV501 identified by 501;  
  
### Tài khoản cho trưởng phòng:  
create user NV102 identified by 102;  
create user NV202 identified by 202;  
create user NV302 identified by 302;  
create user NV402 identified by 402;  
create user NV502 identified by 502;  
...  

### Tài khoản cho trưởng dự án:  
create user NV107 identified by 102;  
create user NV207 identified by 207;  
create user NV307 identified by 307;  
create user NV407 identified by 407;  
create user NV507 identified by 507;  

### Tài khoản cho nhân viên thường:  
create user NV108 identified by 108;  
create user NV108 identified by 108;  
create user NV108 identified by 108;  