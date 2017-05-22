## 1. Tạo tài khoản cho các nhân viên
Áp dụng câu lệnh phía dưới để tạo tài khoản cho các nhân viên trong cơ sở dữ liệu:  
`create user <user name> identified by <password>;`  
  
Cụ thể trong bài tập này:  
  
### Tạo tài khoản cho giám đốc:  
create user NV000 identified by 000;  
  
### Tạo tài khoản cho trưởng chi nhánh:  
create user NV101 identified by 101;  
create user NV201 identified by 201;  
create user NV301 identified by 301;  
create user NV401 identified by 401;  
create user NV501 identified by 501;  
  
### Tạo tài khoản cho trưởng phòng:  
create user NV102 identified by 102;  
create user NV202 identified by 202;  
create user NV302 identified by 302;  
create user NV402 identified by 402;  
create user NV502 identified by 502;  
...  
  
### Tạo tài khoản cho trưởng dự án:  
create user NV107 identified by 102;  
create user NV207 identified by 207;  
create user NV307 identified by 307;  
create user NV407 identified by 407;  
create user NV507 identified by 507;  
  
### Tạo tài khoản cho nhân viên thường:  
create user NV108 identified by 108;  
create user NV208 identified by 208;  
create user NV308 identified by 308;  
create user NV408 identified by 408;  
create user NV508 identified by 508;  
...  
  
## 2. Tạo các role trong công ty
Áp dụng câu lệnh phía dưới để tạo các role phù hợp:  
`create role <role name>; ` 
  
Cụ thể trong bài tập này:  
  
### Tạo role cho Giám đốc:  
create role GiamDoc  
  
### Tạo role cho Trưởng chi nhánh:  
create role TruongChiNhanh

### Tạo role cho Trưởng phòng:  
create role TruongPhong  
  
### Tạo role cho Trưởng dự án:  
create role TruongDuAn  
  
