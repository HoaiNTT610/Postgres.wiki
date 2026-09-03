[Logical Replication Slots](url)

https://www.interdb.jp/pg/pgsql01/02.html
<pre>
Cluster (Database Instance) -> {Database} -> {Tablespaces} 
-> Relations (Tables/Indexes) -> Segments / Files 
-> Pages (Blocks) ->Tuples (Rows)
</pre>

# **DB Cluster Logical**

<img width="688" height="195" alt="image" src="https://github.com/user-attachments/assets/999e415a-8345-43d8-a5b0-13571fd0886e" />
<pre>
Một Cluster là một tập hợp các database được quản lý bởi một instance Postgres duy nhất. 
Bạn quản lý Users/Roles, Databases, Schemas, và Permissions.
</pre>

# **DB Cluster Physical**
<pre>
Toàn bộ dữ liệu nằm trong thư mục $PGDATA.
Mỗi database là một thư mục con (đặt tên theo OID)
Mỗi table/index là một hoặc nhiều tệp tin vật lý (mặc định tối đa 1GB/file để dễ quản lý ở tầng OS)
</pre>

<pre>
Ví dụ: Để tìm đường dẫn file của bảng users, chạy câu lệnh sau:
SELECT pg_relation_filepath('users');
Kết quả có thể hiển thị dạng: base/16384/16399
- base/: Thư mục mặc định chứa dữ liệu của các database.
- 16384: OID của Database chứa bảng này.
- 16399: OID (hoặc Filenode) của chính bảng users. Đây chính là tên file vật lý trên ổ cứng.
</pre>
<img width="800" height="429" alt="image" src="https://github.com/user-attachments/assets/6d05e3d0-6d0d-47cc-b548-85f4229645a2" />

<pre>
PostgreSQL quản lý các table file trên ổ đĩa dựa trên quy tắc Segmentation:
- Kích thước mỗi file vật lý của bảng/chỉ mục giới hạn là 1 GB
+ được định nghĩa bởi cấu hình RELSEG_SIZE
- Nếu bảng lớn hơn 1GB, Postgres sẽ tự động cắt nhỏ thành các file:
+ relfilenode (file đầu tiên),
+ relfilenode.1,
+ relfilenode.2, v.v.
</pre>

<img width="635" height="84" alt="image" src="https://github.com/user-attachments/assets/b61c4c8f-86c0-4355-8d82-07028aab7f30" />

<pre>
Bên cạnh file dữ liệu chính (chứa các hàng/row dữ liệu), một bảng có thể có thêm 3 loại file phụ:
- suffixed with ‘_fsm’: free space map
+ giúp Postgres nhanh chóng tìm thấy trang (page) nào còn chỗ trống để chèn dữ liệu mới (INSERT)
+ mà không cần quét toàn bộ bảng.
- suffixed with ‘_vm’: visibility map
+ File này tối ưu hóa cho các tiến trình Vacuum (dọn dẹp) và Index-Only Scans.
</pre>

<pre>
Khi tạo bảng: CREATE TABLE users (...);
PostgreSQL tạo:
- 1 heap file chính (chứa dữ liệu row)
- các file phụ:
+ FSM (Free Space Map)
+ VM (Visibility Map)
+ index files (nếu có)
</pre>


# Layout of a File & Layout of a Page

## **Layout of a File**
<pre>
Heap Table/ Index
- PostgreSQL chia nhỏ table, index thành các file (gọi là các segment file)
- kích thước mặc định tối đa là 1GB mỗi file
- table: relfilenode (file đầu tiên), relfilenode.1, relfilenode.2, v.v.
- index: index_oid, index_oid.1, index_oid.2, v.v.
Free Space Map (FSM) và Visibility Map (VM)
- mỗi bảng có một file FSM và một file VM
</pre>

<pre>
Bên trong một file (Heap table file, Index file, Free Space Map file hoặc Visibility Map file)
- được chia thành các Page
- Mỗi Page có kích thước cố định (mặc định 8 KB = 8192 bytes) 
- Mỗi Page được đánh số thứ tự (bắt đầu từ 0), gọi là Block numbers
Khi tất cả các Page hiện tại trong file đã đầy:
- PostgreSQL sẽ thêm một Page trống mới vào ngay cuối tệp.

Block numbers để tính toán vị trí (File offset) của dữ liệu trên ổ cứng để PostgreSQL đọc nhanh hơn
- Nhờ Block number:
+ hệ điều hành có thể nhảy thẳng (lseek) đến vị trí block đó trên ổ cứng
+ mà không cần quét từ đầu file.

Giải thích thêm về File Offset: 
File Offset = Block Number * Block Size
Ví dụ PostgreSQL muốn đọc Block số 3, nó sẽ dùng công thức:
- Block Size = Page Size = 8 KB = 8192 bytes
+ Block 0: Bắt đầu từ byte 0 (Offset 0 của file)
+ Block 1: Bắt đầu từ byte 8192 (Offset 8192 của file)
+ Block 2: Bắt đầu từ byte 16384 (Offset 16384 của file)

</pre>
<img width="815" height="359" alt="image" src="https://github.com/user-attachments/assets/7678cf0f-a81a-4353-9bfc-6a983ab153cc" />

<pre>
Một heap table = một file vật lý.
Trong file chứa nhiều heap page (block)
</pre>

## **Layout of a Page**

<img width="718" height="407" alt="image" src="https://github.com/user-attachments/assets/88511c7f-9847-4da0-94c8-c653fa6dbed1" />

<pre>
Ví dụ: 
- page size = 8192 bytes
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
</pre>

<pre>
Cấu trúc Page giúp tối ưu hóa Buffer Pool như thế nào?
1. Tận dụng tối đa Line Pointers (ItemId) để tránh khóa (Locking)
Khi một câu lệnh SQL chạy, nó quét mảng Line Pointers ở đầu trang trước.
- Mảng này rất nhỏ gọn.
- Nhờ cấu trúc phân tách giữa Con trỏ (chạy từ trên xuống) và Dữ liệu Tuple (chạy từ dưới lên)
-> Postgres có thể kiểm tra nhanh Visibility của dòng dữ liệu thông qua con trỏ và metadata
-> mà không cần tốn chi phí giải mã toàn bộ nội dung Tuple nặng nề nằm phía sau.

2. Quản lý trang bẩn (Dirty Pages) và cơ chế Checkpoint
Khi INSERT hoặc UPDATE:
- dữ liệu được sửa đổi trực tiếp trên trang 8KB đang nằm ở RAM (Shared Buffers)
-> Trang này lập tức được đánh dấu là Dirty Page
-> Đồng thời, một bản ghi ngắn gọn về thay đổi đó được ghi vào WAL trên đĩa để đảm bảo an toàn dữ liệu
Định kỳ (dựa trên checkpoint_timeout hoặc max_wal_size):
- tiến trình ngầm của Postgres sẽ quét qua Shared Buffers
-> gom tất cả các Dirty Pages 8KB này lại và ghi (flush) chúng xuống ổ đĩa một cách tuần tự
-> Việc ghi theo từng block 8KB nguyên vẹn giúp tận dụng tối đa băng thông ghi của các ổ đĩa
</pre>

### **Heap Page- Insert**

<img width="381" height="386" alt="image" src="https://github.com/user-attachments/assets/7cda6d6b-4c53-4b78-a8d8-fd219454a08b" />

### **Heap Page- Update**

**UPDATE thường**

Ví dụ: UPDATE users SET email = 'x' WHERE id = 1;

<img width="394" height="296" alt="image" src="https://github.com/user-attachments/assets/4e28681f-b458-47c8-af1a-f121cad16e7d" />

**HOT UPDATE (Heap-Only Tuple)**
<pre>
Điều kiện:
- Không update column có index
- Cùng page còn free space
</pre>
<img width="393" height="394" alt="image" src="https://github.com/user-attachments/assets/23e4558a-d582-4beb-9443-fbbc0e012cd0" />

### **Heap Page- Delete**

**DELETE (chưa VACUUM)**

<img width="394" height="401" alt="image" src="https://github.com/user-attachments/assets/0b29f3c6-1a67-490c-844c-827526c0dab9" />

**Sau VACUUM**

<img width="394" height="375" alt="image" src="https://github.com/user-attachments/assets/6b045386-094c-4816-885f-ffede0308738" />

**VACUUM FULL / CLUSTER**

<img width="384" height="325" alt="image" src="https://github.com/user-attachments/assets/d6aaad5f-2ef2-4715-8049-190aab2b8de9" />


# **Layout of a Tuple**

<pre>
Tuple được phân làm 2 loại
- usual data tuples
+ Kích thước ≤ ~2KB
+ Lưu trọn vẹn trong heap page
- and TOAST tuples
+ row quá lớn (text, jsonb, bytea, array…)
+ PostgreSQL không trọn vẹn vào heap page
+ Khi đó: Heap tuple chỉ giữ pointer, Data thật nằm trong TOAST table
</pre>

The usual tuple structure

<img width="694" height="470" alt="image" src="https://github.com/user-attachments/assets/e18baaaf-3661-463c-9750-2babef842723" />

<pre>
- t_xmin:
+ ID của transaction đã chèn tuple này vào bảng
- t_xmax:
+ ID của giao dịch đã xóa hoặc cập nhật tuple này
- t_cid
+ Phân biệt nhiều câu lệnh trong cùng 1 transaction
- t_ctid:
+ giá trị t_ctid theo format(vị trí block chứa tupe, vị trí tupe trong block)
</pre>

**Type alignment and padding bytes**

<pre>
Giải thích về Page Offset
Khi Block/Page 8KB đã được nạp vào bộ nhớ (Shared Buffers)
- PostgreSQL cần biết Row (Tuple) đang cần nằm ở đâu bên trong Block đó
- offset 0 = byte đầu tiên của Page
- offset 1 = byte thứ hai của Page
- offset 8 = byte thứ chín của Page
- offset 24 = byte thứ 25 của Page
👉 Offset chỉ là khoảng cách (tính bằng byte) kể từ đầu Page (Block) 8KB.
</pre>

<pre>
Tìm hiểu type alignment và padding bytes
Alignment = đảm bảo dữ liệu bắt đầu tại địa chỉ(offset) phù hợp với kiến trúc CPU.
Địa chỉ (offset) phải chia hết cho kích thước alignment của type đó.
Ví dụ:
- type int2, có kích thước alignment là 2 bytes
+ Địa chỉ (offset) là address % 2 == 0 => offset: 0 hoặc 2 hoặc 4 hoặc 6 hoặc 8......
- type int4, có kích thước alignment là 4 bytes
+ Địa chỉ (offset) là address % 4 == 0 => offset: 0 hoặc 4 hoặc 8 hoặc 12 hoặc 16......
- type int8, có kích thước alignment là 8 bytes
+ Địa chỉ (offset) là address % 8 == 0 => offset: 0 hoặc 8 hoặc 16 hoặc 24 hoặc 32......
</pre>

<img width="695" height="359" alt="image" src="https://github.com/user-attachments/assets/0d543a72-626b-4b3d-93ec-e65c540a1120" />

Ví dụ để hiểu về Alignment
<pre>
TH1: Không có Alignment
Address     Nội dung
--------------------------------
0x1000      int2 byte 0
0x1001      int2 byte 1
0x1002      int8 byte 0
0x1003      int8 byte 1
0x1004      int8 byte 2
0x1005      int8 byte 3
0x1006      int8 byte 4
0x1007      int8 byte 5
0x1008      int8 byte 6
0x1009      int8 byte 7
Bởi vì:
- CPU không đọc dữ liệu từ RAM theo từng byte lẻ tẻ
- mà đọc theo từng khối (word), thường là 8 byte trên hệ điều hành 64-bit.
Nhưng int8 đang nằm như sau:
- Block 1: 0x1000–0x1007
- Block 2: 0x1008–0x100F
Nên CPU phải:
- Read block 1
- Read block 2
- Ghép lại
</pre>

<pre>
TH2: Có Alignment
Postgres sẽ thêm padding.
0x1000      int2 byte 0
0x1001      int2 byte 1
0x1002      padding
0x1003      padding
0x1004      padding
0x1005      padding
0x1006      padding
0x1007      padding
0x1008      int8 byte 0
0x1009      int8 byte 1
0x100A      int8 byte 2
0x100B      int8 byte 3
0x100C      int8 byte 4
0x100D      int8 byte 5
0x100E      int8 byte 6
0x100F      int8 byte 7
int8 nằm gọn trong một block
CPU chỉ cần đọc một block 0x1008-0x100F
</pre>

<pre>
Mỗi kiểu dữ liệu có yêu cầu alignment riêng, được định nghĩa trong catalog pg_type.typalign
typalign: c
- Ý nghĩa: 1-byte aligned
- Ví dụ: char, bool
typalign: s
- Ý nghĩa: 2-byte aligned
- Ví dụ: smallint
typalign: i
- Ý nghĩa: 4-byte aligned
- Ví dụ: integer, real
typalign: d
- Ý nghĩa: 8-byte aligned
- Ví dụ: bigint, double precision, timestamp
</pre>

<img width="815" height="157" alt="image" src="https://github.com/user-attachments/assets/c2da6274-ce7a-450e-b61c-f8deba9f02fa" />

Script kiểm tra lãng phí Padding (Column Tetris)
<pre>
SELECT
    schemaname,
    relname AS table_name,
    pg_size_pretty(pg_relation_size(relid)) AS actual_size,
    pg_size_pretty(is_after_filling_factor) AS expected_size_if_optimized,
    ROUND(100 * (pg_relation_size(relid) - is_after_filling_factor) / 
          NULLIF(pg_relation_size(relid), 0), 2) AS waste_percentage
FROM (
    SELECT
        schemaname,
        relname,
        relid,
        -- Công tính toán ước tính dựa trên cấu trúc cột
        ( (avg_width_sum + 7) / 8 ) * 8 AS is_after_filling_factor
    FROM (
        SELECT
            s.schemaname,
            s.relname,
            s.relid,
            SUM(CASE 
                WHEN t.typname = 'int8' OR t.typname = 'timestamp' THEN 8
                WHEN t.typname = 'int4' OR t.typname = 'date' THEN 4
                WHEN t.typname = 'int2' THEN 2
                WHEN t.typname = 'bool' THEN 1
                ELSE 8 -- Giả định các kiểu khác là 8 cho an toàn
            END) AS avg_width_sum
        FROM pg_stats s
        JOIN pg_attribute a ON s.relname = a.attrelid::regclass::text
        JOIN pg_type t ON a.atttypid = t.oid
        WHERE s.schemaname NOT IN ('pg_catalog', 'information_schema')
          AND a.attnum > 0 -- Bỏ qua hệ thống cột
        GROUP BY s.schemaname, s.relname, s.relid
    ) sub
) final
ORDER BY waste_percentage DESC;
</pre>

# **Table space**
<pre>
Tablespaces
- vị trí lưu trữ vật lý của dữ liệu (table, index…) trên hệ thống file
- A tablespace is an additional data area outside the base directory
</pre>

<img width="721" height="412" alt="image" src="https://github.com/user-attachments/assets/50ae4613-6de4-48b5-bc6a-cc4ea7cb50ab" />

<pre>
Trong hình:
- $PGDATA/pg_tblspc/: chứa các symbolic link trỏ đến vị trí vật lý của các tablespace ngoài thư mục $PGDATA/
- 16386 (new_tblspc): Đây là một symbolic link được đặt tên theo OID của tablespace mới (tên là new_tblspc). 
- Liên kết này trỏ đến vị trí lưu trữ thực tế của tablespace new_tblspc
</pre>

<pre>
A tablespace is a disk location
- where the physical data files of database objects (tables, indexes, sequences, etc.) are stored

PostgreSQL comes with two default tablespaces:
 - The pg_default tablespace:
+ is where PostgreSQL stores all database objects (tables, indexes, sequences, etc.)
+ unless you explicitly specify a different tablespace.
- The pg_global tablespace:
+ stores shared system catalogs that are global to all databases within a single PostgreSQL instance.

Sử dụng Tablespace để:
- phân tán dữ liệu và chỉ mục qua nhiều đĩa hoặc hệ thống lưu trữ khác nhau. 
- Điều này rất quan trọng để tối ưu hóa hiệu suất I/O và quản lý dung lượng.
</pre>

<pre>
Các trường hợp thường gặp
1. Tách DATA và INDEX ra disk khác nhau
CREATE TABLESPACE fast_ssd LOCATION '/ssd_disk';
CREATE TABLESPACE slow_hdd LOCATION '/hdd_disk';
-- Table ở HDD
CREATE TABLE users (...) TABLESPACE slow_hdd;
-- Index ở SSD
CREATE INDEX idx_users_email ON users(email) TABLESPACE fast_ssd;
Lợi ích:
Index scan = random I/O → cần SSD
Table scan = sequential I/O → HDD vẫn ok
</pre>

<pre>
2. Phân tầng storage (hot vs cold data)
dữ liệu mới → SSD
dữ liệu cũ → HDD
-- partition mới
CREATE TABLE orders_2025 PARTITION OF orders
FOR VALUES FROM ('2025-01-01') TO ('2026-01-01')
TABLESPACE fast_ssd;

-- partition cũ
CREATE TABLE orders_2022 PARTITION OF orders
...
TABLESPACE slow_hdd;
👉 Query recent → cực nhanh
👉 Data cũ → rẻ hơn
</pre>

<pre>
3. Giảm contention I/O
Nếu 1 disk:
- vừa đọc table
- vừa đọc index
- vừa WAL
→ bottleneck

👉 Tách ra:
- tablespace A → data
- tablespace B → index
- WAL → disk riêng
</pre>

<pre>
4. Dùng nhiều disk song song
CREATE TABLESPACE ts1 LOCATION '/disk1';
CREATE TABLESPACE ts2 LOCATION '/disk2';

Phân table:
- users → disk1
- orders → disk2
→ tận dụng parallel I/O
</pre>


# **Database Performance**

<img width="1006" height="555" alt="image" src="https://github.com/user-attachments/assets/e7b57a8f-0fa3-453c-979b-dfa66941cc41" />

## **Optimizing Postgres table layout**
<pre>
Trong PostgreSQL, việc tối ưu table layout dựa trên type alignment và padding bytes giúp
- giảm kích thước mỗi row → tăng số row trên mỗi page (8KB) → giảm I/O → query nhanh hơn

Nguyên tắc tối ưu layout
- Nguyên tắc vàng: Sắp xếp column theo alignment giảm dần
- Đặt cột 8-byte trước → 4-byte → 2-byte → 1-byte → variable-length
</pre>

Ví dụ tối ưu thực tế
<pre>
❌ Layout không tối ưu
CREATE TABLE user_bad (
    is_active boolean,
    created_at timestamp,
    score integer,
    user_id bigint
);
Thứ tự này gây nhiều padding.
</pre>

<pre>
✅ Layout tối ưu
CREATE TABLE user_good (
    user_id bigint,
    created_at timestamp,
    score integer,
    is_active boolean
);

Giải thích:
- 8-byte: bigint, timestamp
- 4-byte: integer
- 1-byte: boolean
→ Giảm padding.
</pre>

<pre>
Tại sao tối ưu này quan trọng?
Postgres page size = 8KB
Giả sử:
Layout       | Row size  | Rows per page
--           | --        | --
Không tối ưu | 120 bytes | ~68 rows
Tối ưu       | 104 bytes | ~78 rows

+15% rows/page
→ Ít page hơn
→ Cache hit tốt hơn
→ Query nhanh hơn
Với bảng hàng trăm triệu rows → khác biệt rất lớn
</pre>

### **Các kỹ thuật để tối ưu hóa layout**

<pre>
Column Alignment
- Nếu sắp xếp thứ tự cột không hợp lý
-> Postgres sẽ chèn các "khoảng trống vô nghĩa" vào giữa các cột
-> gây lãng phí dung lượng.

Quy tắc:
- Sắp xếp các cột có kích thước cố định từ lớn đến nhỏ
- sau đó mới đến các cột có kích thước thay đổi (như text, varchar).

Ví dụ:
- Tệ: boolean (1b), bigint (8b), boolean (1b), int (4b).
- Kết quả: Sẽ có nhiều padding giữa các cột để khớp với 8-byte alignment.
- Tốt: bigint (8b), int (4b), boolean (1b), boolean (1b), text.
</pre>

## **HOT (Heap Only Tuple) Updates**
<pre>
HOT (Heap Only Tuple) cho phép Postgres cập nhật hàng mà không cần phải cập nhật Index
, với hai điều kiện kiên quyết:
- Cột được cập nhật không nằm trong bất kỳ Index nào.
- Trang dữ liệu (Data Page) hiện tại còn đủ chỗ trống để chứa phiên bản hàng mới.

Cách thức hoạt động:
Thay vì bắt Index trỏ trực tiếp đến Tuple mới, Postgres tạo một "cầu nối" bên trong Page:
- Index vẫn trỏ đến địa chỉ cũ (Root Tuple).
+ Tại vị trí cũ, Postgres đặt một con trỏ trung gian dẫn đến Tuple mới nằm cùng trong Page đó.
+ Khi truy vấn, Postgres đi từ Index -> Vị trí cũ -> Theo con trỏ HOT -> Lấy dữ liệu mới.
</pre>

<pre>
Thiết lập Fillfactor
- thông số quy định Postgres sẽ để lại bao nhiêu trống trong mỗi Page khi INSERT.
Mặc định là 100 (đầy ắp).
- Ở mức này, HOT gần như không thể xảy ra 
- vì không có chỗ trống cho Tuple mới trong cùng Page.
Lời khuyên:
- Đối với các bảng có tần suất UPDATE cao, hãy hạ fillfactor xuống khoảng 80-90.
- Ví dụ Fillfactor = 80:
+ PostgreSQL chỉ lấp đầy 80% trang,
+ dành 20% còn lại cho các bản sao dữ liệu phát sinh từ lệnh UPDATE.
- Việc giảm Fillfactor đồng nghĩa với việc cần nhiều không gian lưu trữ hơn cho cùng một lượng dữ liệu.
- Do đó, chỉ nên điều chỉnh khi:
+ Bảng có tần suất UPDATE cao: Đặc biệt là cập nhật trên các cột không đánh index.
+ Bảng lớn và gặp vấn đề về Bloat: VACUUM không dọn dẹp kịp các dòng chết.
+ Hiệu suất ghi (Write performance) bị nghẽn: Do phải cập nhật Index liên tục.
</pre>

## Quản lý TOAST
<pre>

</pre>

## Index phù hợp
<pre>
Layout của Table ảnh hưởng trực tiếp đến hiệu quả của Index:
- BRIN Index (Block Range Index):
+ Cực kỳ hiệu quả cho các bảng khổng lồ có dữ liệu sắp xếp theo thời gian (tự tương quan vật lý cao).
+ Thay vì lưu vị trí từng hàng, nó lưu giá trị Min/Max của mỗi block 8KB.
+ Layout: Dữ liệu phải được INSERT theo thứ tự (ví dụ: created_at).
- Covering Indexes (INCLUDE):
+ Thêm các cột hay dùng vào Index nhưng không dùng để tìm kiếm.
+ Điều này cho phép Index Only Scan, tránh việc phải "nhảy" vào Table Layout (Heap) để lấy dữ liệu.
</pre>

## Partitioning
<pre>

</pre>

# Hệ thống write-heavy (log/event)
<pre>
Hệ thống write-heavy (log/event) có pattern rất khác OLTP thông thường:
- INSERT liên tục (append-only)
- Ít UPDATE, gần như không DELETE (hoặc delete theo batch/time)
- Query chủ yếu theo time range + filter
→ nếu design giống OLTP bình thường → sẽ nhanh chóng:
- bloat
- index chậm
- autovacuum quá tải
- disk I/O nghẽn
3 rule quan trọng nhất:
- Append-only (tránh update)
- Partition theo time
- Tối giản index
</pre>