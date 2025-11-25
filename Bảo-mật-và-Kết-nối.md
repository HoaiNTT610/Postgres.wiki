**Role Management:**

- Quản lý người dùng, vai trò (Roles), 
- và quyền hạn (Permissions - GRANT/REVOKE) theo mô hình Principle of Least Privilege.

**Authentication Methods:** 

Cấu hình các phương thức xác thực (pg_hba.conf):

Trust: Máy chủ tự động tin cậy người dùng mà không cần mật khẩu hay bất kỳ kiểm tra nào khác. 

Peer:
- Chỉ hoạt động trên các kết nối Socket Unix cục bộ. 
- Máy chủ lấy tên người dùng của hệ điều hành hiện tại của client và sử dụng nó làm tên người dùng database. 

MD5: Yêu cầu mật khẩu 

SCRAM-SHA-256: 
- Yêu cầu mật khẩu
- Sử dụng thuật toán băm mật khẩu mạnh SCRAM-SHA-256

<img width="643" height="294" alt="image" src="https://github.com/user-attachments/assets/679d18c5-5f25-4654-8c10-24e4190e69e4" />


# **SSL/TLS:**

Thiết lập kết nối bảo mật bằng SSL/TLS để mã hóa dữ liệu truyền tải giữa client và server.

Ví dụ: Thay vì host all all 0.0.0.0/0 md5, bạn sử dụng:

hostssl all all 0.0.0.0/0 scram-sha-256

(Sử dụng hostssl để chỉ cho phép kết nối qua SSL).

Nếu không sử dụng SSL/TLS cho kết nối PostgreSQL, dữ liệu truyền tải giữa máy khách (client) và máy chủ (server) sẽ ở dạng văn bản thuần túy (plain text). Điều này dẫn đến những rủi ro bảo mật nghiêm trọng sau

**Cấu hình trên Máy chủ PostgreSQL**

