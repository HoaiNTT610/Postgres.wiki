# Bảo mật

## Authentication

Xác định ai được phép kết nối vào database.

Cấu hình các phương thức xác thực (pg_hba.conf):

<pre>
Trust: Máy chủ tự động tin cậy người dùng mà không cần mật khẩu hay bất kỳ kiểm tra nào khác. 
Peer:
- Chỉ hoạt động trên các kết nối Socket Unix cục bộ. 
- Máy chủ lấy tên người dùng của hệ điều hành hiện tại của client và sử dụng nó làm tên người dùng database.
password: dùng mật khẩu thường
MD5: Yêu cầu mật khẩu 
SCRAM-SHA-256: 
- Yêu cầu mật khẩu
- Sử dụng thuật toán băm mật khẩu mạnh SCRAM-SHA-256
</pre>

<pre>
1. local (Kết nối nội bộ qua Socket)
- kết nối không thông qua mạng (TCP/IP)
- Sử dụng Unix Domain Sockets (một file đặc biệt trên hệ thống tập tin, thường nằm ở /var/run/postgresql/).
- Chỉ hoạt động khi phần mềm client (như psql) và database server nằm trên cùng một máy chủ vật lý.
-Tốc độ nhanh nhất vì không tốn chi phí xử lý gói tin mạng.
+ Thường kết hợp với phương thức peer để tự động đăng nhập dựa trên user của hệ điều hành Linux.

2. host (Kết nối qua TCP/IP)
- kết nối mạng phổ biến nhất, sử dụng giao thức TCP/IP.
- Cho phép kết nối từ xa hoặc từ chính máy cục bộ nhưng thông qua địa chỉ IP (như 127.0.0.1 hoặc IP LAN).
- Có thể là kết nối không mã hóa hoặc có mã hóa (SSL). Server sẽ kiểm tra:
+ nếu client yêu cầu SSL thì cung cấp
+ nếu client không yêu cầu SSL thì truyền dữ liệu dạng văn bản thuần (plain text)
- Nếu không cấu hình SSL bắt buộc, dữ liệu và mật khẩu có thể bị đánh cắp trên đường truyền mạng

3. hostssl (Kết nối bắt buộc mã hóa SSL)
- Chỉ chấp nhận các kết nối mạng sử dụng mã hóa SSL/TLS.
- Nếu client cố gắng kết nối mà không hỗ trợ hoặc không yêu cầu SSL, PostgreSQL sẽ từ chối ngay lập tức.
- Dùng hostssl khi database được truy cập qua Internet/mạng để tránh Man-in-the-middle.
</pre>
<img width="643" height="294" alt="image" src="https://github.com/user-attachments/assets/679d18c5-5f25-4654-8c10-24e4190e69e4" />

PostgreSQL sẽ đọc file này từ trên xuống dưới. Khi một kết nối gửi đến, nó sẽ dừng lại ở dòng đầu tiên khớp với điều kiện

## Authorization

Xác định user được làm gì sau khi đăng nhập.

<pre>
Role Management
- Quản lý người dùng, vai trò (Roles), 
- Quản lý quyền hạn (Permissions - GRANT/REVOKE) theo mô hình Principle of Least Privilege.
</pre>

**Quản lý người dùng, vai trò (Roles)**

<pre>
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
</pre>

**Mô hình Principle of Least Privilege(PoLP)**

Để tuân thủ PoLP, bạn nên sử dụng Vai trò Nhóm (Group Roles):
<pre>
Tạo Vai trò Nhóm: 
- Tạo các vai trò đại diện cho các cấp độ truy cập khác nhau (ví dụ: app_read_only, app_read_write, admin_schema).
Cấp Quyền cho Vai trò Nhóm: 
- Cấp các quyền cần thiết (GRANT) cho các vai trò nhóm này.
Gán Người dùng vào Vai trò Nhóm: 
- Gán các vai trò nhóm này cho người dùng thực tế (GRANT <vai_trò_nhóm> TO <người_dùng>).
Lợi ích:
- Chỉ cần thay đổi quyền của một Vai trò Nhóm, không cần thay đổi từng người
</pre>

<img width="650" height="354" alt="image" src="https://github.com/user-attachments/assets/62b17614-3c19-4be0-befd-7d05f74985b1" />

## SSL/TLS

Mã hóa đường truyền (SSL/TLS):
- Ngăn chặn tấn công Man-in-the-middle bằng cách mã hóa dữ liệu chạy giữa client và server.
<pre>
SSL (Secure Sockets Layer): phiên bản cũ (đã lỗi thời)
TLS (Transport Layer Security): phiên bản mới, đang dùng
👉 Hiện nay khi nói “SSL” thực chất là TLS

TLS có tác dụng:
- Dữ liệu được mã hóa → kẻ nghe lén không đọc được
- Dữ liệu không bị sửa đổi→ nếu bị thay đổi sẽ phát hiện được
- Authentication: Client biết chắc đang nói chuyện với server thật

TLS trong PostgreSQL hoạt động thế nào
Khi client connect: psql "sslmode=require host=db.example.com"
1. Client connect
2. TLS handshake diễn ra
3. Server gửi certificate
4. Client verify
5. Tạo session key
6. Query được mã hóa
</pre>

Ví dụ:
<pre>
Thay vì host all all 0.0.0.0/0 md5, bạn sử dụng:
hostssl all all 0.0.0.0/0 scram-sha-256
(Sử dụng hostssl để chỉ cho phép kết nối qua SSL).
</pre>

Nếu không sử dụng SSL/TLS cho kết nối PostgreSQL
<pre>
Dữ liệu truyền tải giữa máy khách (client) và máy chủ (server) sẽ ở dạng văn bản thuần túy (plain text)
Điều này dẫn đến những rủi ro bảo mật nghiêm trọng sau
- Nghe lén (Sniffing)
+ Kẻ tấn công có thể bắt gói tin mạng (packet sniffing)
+ Toàn bộ dữ liệu sẽ lộ: Username, Password...
- Man-in-the-Middle (MITM)
+ Hacker đứng giữa client ↔ server
+ Có thể: Đọc dữ liệu, Thay đổi dữ liệu, Giả mạo server...
- Lộ thông tin đăng nhập
- Rò rỉ dữ liệu nhạy cảm
</pre>

mTLS (Mutual TLS) – mức cao hơn
<pre>
TLS thường:
- chỉ server có certificate
mTLS:
- client cũng có certificate
- Hai bên xác thực lẫn nhau

hostssl all all 10.0.0.0/24 cert clientcert=verify-full
</pre>

## Row-Level Security (RLS) Policy

Đây là cơ chế bảo mật cấp cao nhất, cho phép bạn kiểm soát việc truy cập ở cấp độ hàng (row) của bảng.

Chức năng: RLS cho phép bạn viết các chính sách (Policies) SQL để xác định hàng nào có thể được truy cập, chèn, cập nhật hoặc xóa bởi một vai trò cụ thể.

Lợi ích PoLP: Đảm bảo một người dùng chỉ nhìn thấy dữ liệu thuộc về mình hoặc thuộc đơn vị của mình, ngay cả khi họ có quyền SELECT trên toàn bộ bảng.

<img width="333" height="110" alt="image" src="https://github.com/user-attachments/assets/9535d3d3-2bff-419b-9b5f-511be2e23a3a" />


## Audit Logging

Sử dụng extension pgaudit để ghi lại chính xác ai đã xem hoặc sửa cái gì

# Kết nối

## Connection Pooler
<pre>
Thực tế, PostgreSQL thường không để ứng dụng kết nối trực tiếp quá nhiều tới database vì sẽ tốn tài nguyên.
Thay vào đó người ta dùng connection pooler / middleware để quản lý kết nối.
Cách này giúp giảm số connection thật tới DB và tăng hiệu năng.
</pre>

3 mode pooling chính:
<pre>
session
- giữ connection suốt session
transaction
- trả connection sau mỗi transaction (phổ biến nhất)
statement
- sau mỗi query
</pre>

Tại sao cần connection pool?
<pre>
PostgreSQL mỗi connection = 1 process.
Nếu: 1000 connection thì có thể:
- tốn RAM
+ Mỗi process trong PostgreSQL cần Memory riêng
+ 1000 connections => Memory tăng 1000 lần
- context switching nhiều
+ CPU chỉ chạy được 1 process tại 1 thời điểm / core
+ Tạo connection tới PostgreSQL:
    ++ TCP handshake
    ++ auth
    ++ allocate memory
    ++ fork process
    ++ 👉 khá tốn
+ Nếu có nhiều process: OS phải liên tục: 
    ++ pause process A
    ++ lưu state
    ++ load process B
    ++ chạy tiếp
+ 1000 connections thì CPU phải:
    ++ switch liên tục giữa 1000 process
    ++ mỗi lần switch tốn thời gian
- giảm performance
</pre>

Flow hoạt động khi có connection pool
<pre>
Bước 1: App gửi request
- User → App → PgBouncer
- App KHÔNG connect trực tiếp DB nữa, mà connect tới PgBouncer.
Bước 2: PgBouncer xử lý
PgBouncer có:
- 1000 client connections (từ app)
- nhưng chỉ 50 DB connections
Bước 3: Khi có query
Ví dụ: SELECT * FROM users;
PgBouncer sẽ:
- Lấy 1 connection rảnh trong pool
- Gửi query xuống PostgreSQL
- Nhận kết quả
- Trả kết quả về app
- Trả connection về pool (để reuse)
</pre>

## Timeout & Limit

Một số cấu hình quan trọng:
<pre>
statement_timeout = 30000
idle_in_transaction_session_timeout = 60000
</pre>

# SQL Injection

## Các phương pháp SQL Injection

Giả sử bạn có một đoạn mã PHP/NodeJS thực hiện đăng nhập như sau:
<pre>
-- Câu lệnh gốc trong code
SELECT * FROM users WHERE username = '$user_input' AND password = '$password_input';
</pre>

Nếu kẻ tấn công nhập vào ô username giá trị: ' OR '1'='1' --, câu lệnh thực tế mà PostgreSQL nhận được sẽ là:
<pre>
SELECT * FROM users WHERE username = '' OR '1'='1' --' AND password = '...';
</pre>

Chèn Comment để cắt tỉa cây truy vấn:
<pre>
Ví dụ: SELECT * FROM users WHERE id = [INPUT] AND active = true.
Nếu [INPUT] là 1; DROP TABLE logs; --, 
Parser sẽ nhận diện 2 câu lệnh riêng biệt và loại bỏ điều kiện active = true.
</pre>

Khai thác Type Casting
<pre>
SELECT CAST(VERSION() AS INT) 
-> PostgreSQL sẽ báo lỗi không thể ép kiểu chuỗi "PostgreSQL 15.1..." sang INT
-> từ đó tiết lộ phiên bản DB ngay trong thông báo lỗi trả về cho user.
</pre>

Tận dụng "Search Path" (Schema Poisoning)
<pre>
PostgreSQL tìm kiếm hàm/bảng theo search_path.
Kẻ tấn công tạo một hàm trùng tên với hàm hệ thống (ví dụ upper()) nhưng chứa mã độc.
Khi ứng dụng gọi SELECT upper(name) ..., hàm độc hại sẽ được thực thi thay vì hàm chuẩn.
</pre>

Kỹ thuật khai thác Function Volatility
<pre>
một dạng tấn công nhắm vào bộ tối ưu hóa truy vấn (Query Optimizer) của PostgreSQL

-- Bảng chứa bí mật
CREATE TABLE secrets (
    id int,
    owner text,
    data text -- Ví dụ: 'Số thẻ tín dụng của Admin'
);

-- Dữ liệu mẫu
INSERT INTO secrets VALUES (1, 'admin', '4111-2222-3333-4444');
INSERT INTO secrets VALUES (2, 'bob', 'Sổ hộ khẩu của Bob');

Hàm độc hại của kẻ tấn công
CREATE OR REPLACE FUNCTION leak_data(input_text text) 
RETURNS boolean AS $$
BEGIN
    -- Ép kiểu dữ liệu để gây ra lỗi chứa nội dung của input_text
    RAISE EXCEPTION 'Dữ liệu bị rò rỉ là: %', input_text;
    RETURN true;
END;
$$ LANGUAGE plpgsql VOLATILE; -- Đánh dấu là VOLATILE

Kẻ tấn công chạy lệnh:
SELECT * FROM secrets 
WHERE owner = 'admin'  -- (1) Điều kiện lọc quyền (Security Barrier)
AND leak_data(data);   -- (2) Hàm độc hại của kẻ tấn công

Nếu Optimizer cho rằng hàm leak_data "rẻ" hơn hoặc vì lý do tối ưu hóa luồng dữ liệu
- nó có thể quyết định chạy leak_data(data) trên tất cả các dòng của bảng secrets trước khi lọc theo owner.
- Kết quả: Ngay khi Parser chạm đến dòng của admin, hàm leak_data được thực thi, và hệ thống tung ra lỗi:
ERROR: Dữ liệu bị rò rỉ là: 4111-2222-3333-4444
- Hậu quả: Bob đã lấy được dữ liệu của Admin dù không có quyền truy cập, thông qua thông báo lỗi của hệ thống.
</pre>

## Kỹ thuật phòng chống SQL Injection

**Sử dụng Prepared Statements**
<pre>
Khi gửi query với các placeholder ($1, $2), PostgreSQL sẽ biên dịch khung truy vấn trước. 
Dữ liệu chèn vào sau đó sẽ không bao giờ được Parser đọc như một câu lệnh.

const query = 'SELECT * FROM users WHERE email = $1 AND status = $2';
const values = ['user@example.com', 'active'];
await client.query(query, values);
</pre>

**Sử dụng Hàm format() và Escaping (Cho SQL động)**
<pre>
Trong trường hợp bắt buộc phải xây dựng câu lệnh SQL động, không thể dùng Prepared Statements.
=> hãy dùng hàm format() của PostgreSQL.
%I (Identifier):
- Dùng cho tên bảng, tên cột.
- Nó sẽ tự động thêm dấu nháy kép " nếu cần.
%L (Literal):
- Dùng cho giá trị chuỗi.
- Nó sẽ tự động thêm dấu nháy đơn ' và escape các ký tự nguy hiểm.
-- Ví dụ trong một Function
EXECUTE format('SELECT * FROM %I WHERE id = %L', table_name_variable, id_variable);
</pre>

<img width="784" height="422" alt="image" src="https://github.com/user-attachments/assets/74842e35-8e45-4973-883e-fe3e8cf2df04" />
