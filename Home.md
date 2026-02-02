https://www.interdb.jp/pg/pgsql01/02.html

# **Database Cluster, Databases and Tables**

**Logical structure of a database cluster**

<img width="688" height="195" alt="image" src="https://github.com/user-attachments/assets/999e415a-8345-43d8-a5b0-13571fd0886e" />

     Find database oid:
     SELECT datname, oid FROM pg_database WHERE datname = 'sampledb';
     
     Find table oid:
     SELECT relname, oid FROM pg_class WHERE relname = 'sampletbl'


**Physical Structure of Database Cluster**

variable PGDATA: thư mục hiện tại của Database Cluster

<img width="800" height="429" alt="image" src="https://github.com/user-attachments/assets/6d05e3d0-6d0d-47cc-b548-85f4229645a2" />

When the file size of tables and indexes exceeds 1GB, PostgreSQL creates a new file named like relfilenode.1 and uses it. 
- If the new file is filled up, PostgreSQL will create another new file named like relfilenode.2 and so on.

<img width="635" height="84" alt="image" src="https://github.com/user-attachments/assets/b61c4c8f-86c0-4355-8d82-07028aab7f30" />

each table has two associated files:
- suffixed with ‘_fsm’: free space map
- suffixed with ‘_vm’: visibility map

**Tablespaces**

A tablespace is an additional data area outside the base directory

<img width="721" height="412" alt="image" src="https://github.com/user-attachments/assets/50ae4613-6de4-48b5-bc6a-cc4ea7cb50ab" />

Trong hình:
- $PGDATA/pg_tblspc/: chứa các symbolic link trỏ đến vị trí vật lý của các tablespace ngoài thư mục $PGDATA/
- 16386 (new_tblspc): Đây là một symbolic link được đặt tên theo OID của tablespace mới (tên là new_tblspc). 
- Liên kết này trỏ đến vị trí lưu trữ thực tế của tablespace new_tblspc


A tablespace is a disk location where the physical data files of database objects (tables, indexes, sequences, etc.) are stored

PostgreSQL comes with two default tablespaces:
 - The pg_default tablespace is where PostgreSQL stores all database objects (tables, indexes, sequences, etc.) unless you explicitly specify a different tablespace.
- The pg_global tablespace stores shared system catalogs that are global to all databases within a single PostgreSQL instance.

**Layout of a Heap Table File**

Inside a data file (heap table, index, free space map, and visibility map)
- it is divided into many pages (or many blocks)
- fixed length of a page: default 8192 bytes (8 KB)
- The pages are numbered sequentially from 0, and these numbers are called block numbers. 
- If the file is full, PostgreSQL adds a new empty page to the end of the file to increase the file size.

<img width="815" height="359" alt="image" src="https://github.com/user-attachments/assets/7678cf0f-a81a-4353-9bfc-6a983ab153cc" />

**Layout thực sự của 1 PostgreSQL heap page (8 KB)**

<img width="718" height="407" alt="image" src="https://github.com/user-attachments/assets/88511c7f-9847-4da0-94c8-c653fa6dbed1" />

pd_lower: đi từ dưới lên

pd_upper: đi từ trên xuống

Ví dụ: 
- page size = 8192 bytes (chuẩn PostgreSQL)
- Page header: 24 bytes
- Mỗi ItemId (line pointer): 4 bytes

Khi page mới được tạo: – page trống
- pd_lower = 24       (header)
- pd_upper = 8192
- free_space = 8192 - 24 = 8168 bytes

INSERT 1: tuple #1 size = 120 bytes
- pd_upper = 8192 - 120 = 8072
- pd_lower = 24 + 4 = 28 ---Thêm 1 line pointer → tăng pd_lower
- free_space = pd_upper - pd_lower = 8072 - 28 = 8044 bytes

INSERT 2: tuple #2 size = 200 bytes
- pd_upper = 8072 - 200 = 7872
- pd_lower = 28 + 4 = 32
- free_space = 7872 - 32 = 7840 bytes

**Layout of a Heap tuple**

Tuple được phân làm 2 loại
- usual data tuples
- and TOAST tuples

The usual tuple structure

<img width="671" height="121" alt="image" src="https://github.com/user-attachments/assets/2e5b4591-477c-4658-ae02-138eb32753c7" />

- t_xmin: ID của transaction đã chèn tuple này vào bảng
- t_xmax: ID của giao dịch đã xóa hoặc cập nhật tuple này
- t_cid
- t_ctid: giá trị t_ctid theo format (vị trí block chứa tupe, vị trí tupe trong block)


# **Database Performance**

<img width="1006" height="555" alt="image" src="https://github.com/user-attachments/assets/e7b57a8f-0fa3-453c-979b-dfa66941cc41" />

**Tuning Parameters**

# **Table space**

Sử dụng Tablespace để:
- phân tán dữ liệu và chỉ mục qua nhiều đĩa hoặc hệ thống lưu trữ khác nhau. 
- Điều này rất quan trọng để tối ưu hóa hiệu suất I/O và quản lý dung lượng.

Về mặt kỹ thuật, Tablespace hoạt động bằng cách tạo một liên kết tượng trưng (symbolic link) từ thư mục $PGDATA/pg_tblspc/<OID> trỏ đến thư mục vật lý bạn chỉ định (LOCATION).

Khi PostgreSQL cần truy cập bảng hoặc chỉ mục trong Tablespace đó, nó theo liên kết tượng trưng này để tìm dữ liệu trên đĩa tương ứng.

# **Page Layout Optimizer**

Page Layout Optimizer không phải là một module độc lập với tên gọi này trong PostgreSQL. 

Đây là tập hợp các cơ chế và thuật toán trong Storage Engine giúp:
- Tối ưu sử dụng không gian trong một page
- Giảm fragmentation
- Giảm I/O khi đọc page
- Hỗ trợ HOT updates (Heap-Only Tuple)
- Hỗ trợ VACUUM thu hồi space

Cơ chế “optimizer” thực tế trong PostgreSQL

INSERT
- PostgreSQL tìm page có free space ≥ tuple size
- Chọn page tối ưu (FSM) → tránh random I/O

UPDATE
- Nếu HOT update: đặt tuple mới cùng page
- Nếu không đủ space → insert page khác, cắt cột HOT chain

DELETE
- Không xóa tuple vật lý ngay
- Đánh dấu dead, VACUUM dọn dẹp
- Giữ layout page ổn định

VACUUM FULL / CLUSTER
- Dồn toàn bộ tuples lên đầu page / segment
- Giảm fragmentation
- Tối ưu layout trên toàn database

