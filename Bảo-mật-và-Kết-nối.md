# **Role Management:**

- Quản lý người dùng, vai trò (Roles), 
- và quyền hạn (Permissions - GRANT/REVOKE) theo mô hình Principle of Least Privilege.

**Quản lý người dùng, vai trò (Roles)**

Các Thuộc Tính (Options) Quan trọng của Role

LOGIN:
- Cho phép role kết nối với cơ sở dữ liệu (tức là nó là một "người dùng" thực sự).
- Role không có LOGIN thường được dùng làm nhóm.

SUPERUSER:
- Cấp cho role tất cả các đặc quyền (quyền hạn cao nhất), bỏ qua tất cả các kiểm tra quyền hạn.

CREATEDB:
- Cho phép role tạo cơ sở dữ liệu mới.

CREATEROLE:
- Cho phép role tạo, sửa đổi và xóa các role khác.

INHERIT / NOINHERIT:
- Mặc định là INHERIT. Role có thể kế thừa các quyền hạn của các role mà nó là thành viên.
- Nếu là NOINHERIT, role phải tự mình được cấp các quyền hạn đó.

CONNECTION LIMIT số:
- Giới hạn số lượng kết nối đồng thời mà role này có thể tạo.

VALID UNTIL 'thời_gian':
- Đặt thời điểm mà mật khẩu hoặc role không còn hợp lệ nữa.

**Mô hình Principle of Least Privilege(PoLP)**

Để tuân thủ PoLP, bạn nên sử dụng Vai trò Nhóm (Group Roles):

Tạo Vai trò Nhóm: 
- Tạo các vai trò đại diện cho các cấp độ truy cập khác nhau (ví dụ: app_read_only, app_read_write, admin_schema).

Cấp Quyền cho Vai trò Nhóm: 
- Cấp các quyền cần thiết (GRANT) cho các vai trò nhóm này.

Gán Người dùng vào Vai trò Nhóm: 
- Gán các vai trò nhóm này cho người dùng thực tế (GRANT <vai_trò_nhóm> TO <người_dùng>).

Lợi ích: Bạn chỉ cần thay đổi quyền của một Vai trò Nhóm, và tất cả người dùng thuộc nhóm đó sẽ nhận được cập nhật quyền mà không cần thay đổi từng người dùng.

<img width="650" height="354" alt="image" src="https://github.com/user-attachments/assets/62b17614-3c19-4be0-befd-7d05f74985b1" />

## **Row-Level Security (RLS) Policy**

Đây là cơ chế bảo mật cấp cao nhất, cho phép bạn kiểm soát việc truy cập ở cấp độ hàng (row) của bảng.

Chức năng: RLS cho phép bạn viết các chính sách (Policies) SQL để xác định hàng nào có thể được truy cập, chèn, cập nhật hoặc xóa bởi một vai trò cụ thể.

Lợi ích PoLP: Đảm bảo một người dùng chỉ nhìn thấy dữ liệu thuộc về mình hoặc thuộc đơn vị của mình, ngay cả khi họ có quyền SELECT trên toàn bộ bảng.

<img width="333" height="110" alt="image" src="https://github.com/user-attachments/assets/9535d3d3-2bff-419b-9b5f-511be2e23a3a" />


# **Authentication Methods:** 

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


# **Audit Logging**

Sử dụng extension pgaudit để ghi lại chính xác ai đã xem hoặc sửa cái gì
