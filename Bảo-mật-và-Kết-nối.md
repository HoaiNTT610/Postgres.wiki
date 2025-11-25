**Role Management:**

- Quản lý người dùng, vai trò (Roles), 
- và quyền hạn (Permissions - GRANT/REVOKE) theo mô hình Principle of Least Privilege.

**Authentication Methods:** 

Cấu hình các phương thức xác thực (pg_hba.conf) như 
- Trust, 
- Peer, 
- MD5, 
- SCRAM-SHA-256, và hiểu sự khác biệt giữa chúng.

**SSL/TLS:**

Thiết lập kết nối bảo mật bằng SSL/TLS để mã hóa dữ liệu truyền tải giữa client và server.

Ví dụ: Thay vì host all all 0.0.0.0/0 md5, bạn sử dụng:

hostssl all all 0.0.0.0/0 scram-sha-256

(Sử dụng hostssl để chỉ cho phép kết nối qua SSL).