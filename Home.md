https://www.interdb.jp/pg/pgsql01/02.html

# **Database Cluster, Databases and Tables**

**Logical structure of a database cluster**

<img width="688" height="195" alt="image" src="https://github.com/user-attachments/assets/999e415a-8345-43d8-a5b0-13571fd0886e" />

Find database oid: SELECT datname, oid FROM pg_database WHERE datname = 'sampledb';

Find table oid: SELECT relname, oid FROM pg_class WHERE relname = 'sampletbl'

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

A tablespace is a disk location where the physical data files of database objects (tables, indexes, sequences, etc.) are stored

PostgreSQL comes with two default tablespaces:
 - The pg_default tablespace is where PostgreSQL stores all database objects (tables, indexes, sequences, etc.) unless you explicitly specify a different tablespace.
- The pg_global tablespace stores shared system catalogs that are global to all databases within a single PostgreSQL instance.

**Layout of a Heap Table File**

Inside a data file (heap table, index, free space map, and visibility map), it is divided into pages (or blocks)
- fixed length of a page: default 8192 bytes (8 KB)
- The pages are numbered sequentially from 0, and these numbers are called block numbers. 
- If the file is full, PostgreSQL adds a new empty page to the end of the file to increase the file size.

<img width="815" height="359" alt="image" src="https://github.com/user-attachments/assets/7678cf0f-a81a-4353-9bfc-6a983ab153cc" />

**Writing and Reading Tuples**

**Writing Heap Tuples**

<img width="797" height="176" alt="image" src="https://github.com/user-attachments/assets/b77ee774-22f8-4068-8aee-eeeb8c66d228" />

Before inserting: contains just one heap tuple
- The pd_lower: points to the first line pointer
- the pd_upper point to the first heap tuple

After inserting: 
- the second tuple is placed after the first one
- The second line pointer is appended to the first one, and it points to the second tuple
- The pd_lower changes to point to the second line pointer
- the pd_upper to the second heap tuple

**Reading Heap Tuples**

Two typical access methods:

Sequential scan – It reads all tuples in all pages sequentially by scanning all line pointers in each page

B-tree index scan:
- It reads an index file (which is composed of an index key and a TID that points to the target heap tuple)
- If the index tuple with the key that you are looking for has been found, PostgreSQL reads the desired heap tuple using the obtained TID value.

<img width="696" height="496" alt="image" src="https://github.com/user-attachments/assets/7a5a0ed4-c4f3-4b71-aea5-f2b1315bcd23" />

For example, in Figure 1.6(b):
- the TID value of the obtained index tuple is ‘(block = 7, Offset = 2)’. 
- This means that the target heap tuple is the 2nd tuple in the 7th page within the table
- so PostgreSQL can read the desired heap tuple without unnecessary scanning in the pages.

# **MVCC (Multi-Version Concurrency Control)**

MVCC allows multiple transactions to access the database simultaneously without locking the entire database, thus enhancing performance and consistency

**Key Concepts of MVCC**
- Snapshots: Each transaction sees a “snapshot” of the database as it was at the start of the transaction.
- Tuple Versions: When a row (tuple) is updated, PostgreSQL creates a new version of the row instead of overwriting the existing one
- Transaction IDs (XIDs): Each transaction is assigned a unique ID, which helps determine the visibility of each tuple version for a particular transaction.
- Visibility Rules: PostgreSQL uses visibility rules based on transaction IDs and snapshots to decide which version of a row a transaction should see.

**How MVCC Works**
Insertions: New rows are immediately visible to the inserting transaction but not to others until the transaction is committed.

Updates: 
- Updating a row creates a new version. 
- The old version remains visible to transactions that started before the update, while the new version is visible to those starting after the update.

Deletions: 
- Deleted rows are marked as such but not removed immediately, remaining visible to transactions that started before the deletion until they complete.

Commit and Rollback: 
- Committed transactions make their changes visible to others, while rolled-back transactions discard changes, maintaining database consistency.



**Row Versions:**
 
Mỗi hàng trong bảng PostgreSQL đều được bổ sung hai trường hệ thống ẩn quan trọng:
- xmin (Transaction ID of Creator): ID của giao dịch đã tạo (INSERT) phiên bản hàng này.
- xmax (Transaction ID of Deleter): ID của giao dịch đã xóa (DELETE) hoặc cập nhật (UPDATE) phiên bản hàng này.

**Tính Hiển thị (Visibility):**

**Tầm quan trọng của VACUUM** 
- Hệ thống MVCC tạo ra các phiên bản hàng cũ, đã chết (dead tuples). 
- Các dead tuples này không còn hiển thị với bất kỳ giao dịch nào nhưng vẫn chiếm dung lượng trên đĩa.
- Nếu không được dọn dẹp, các dead tuples sẽ dẫn đến phình to (bloat) của bảng và chỉ mục, làm giảm hiệu suất.

Tiến trình VACUUM (thường được thực hiện tự động bởi Autovacuum) có trách nhiệm:
- Xác định các dead tuples.
- Đánh dấu không gian mà chúng chiếm dụng là có thể tái sử dụng.
- Trong trường hợp VACUUM FULL, nó có thể thu hồi không gian đó về hệ điều hành.
- Ngăn ngừa Wraparound

## **Isolation Levels và MVCC**

## **Quản lý ID Giao dịch (Transaction ID - XID)**

MVCC phụ thuộc vào việc so sánh các ID giao dịch (xmin, xmax) để xác định tính hiển thị. 
- Tuy nhiên, XID chỉ là một số nguyên 32-bit (hoặc 64-bit trong các phiên bản mới hơn cho các mục đích mở rộng), có nghĩa là nó sẽ vòng lặp lại (wraparound) sau khoảng 4 tỷ giao dịch.

A. Vấn đề WraparoundKhi 
- XID quay lại 0, các giao dịch cũ hơn (với XID lớn hơn) sẽ bị hệ thống hiểu nhầm là các giao dịch mới hơn, dẫn đến các phiên bản hàng cũ bỗng nhiên trở thành không hiển thị (hoặc hiển thị không đúng), gây ra lỗi nghiêm trọng.

B. Cơ chế Chống Wraparound (VACUUM FREEZE)MVCC và Độ tuổi XID: 
- PostgreSQL không chỉ so sánh XID mà còn tính toán tuổi (age) của XID.

VACUUM FREEZE: 
- Khi một phiên bản hàng được tạo ra đã rất lâu (quá ngưỡng được định nghĩa bởi autovacuum_freeze_max_age), tiến trình VACUUM sẽ thực hiện FREEZE đối với hàng đó.

FREEZE: 
- Hàng đó được gán một XID đặc biệt (thường là 2, ID của giao dịch bootstrapping) mà hệ thống coi là "đã commit vĩnh viễn".
- Tác dụng: Hàng này sẽ luôn hiển thị với mọi giao dịch mới trong tương lai, bất kể ID giao dịch có bị vòng lặp lại hay không.

## **Bảng pg_clog (Commit Log)**
- Để xác định xem một phiên bản hàng có hiển thị hay không (xmin, xmax), PostgreSQL sử dụng một cấu trúc dữ liệu dùng chung khác (còn gọi là Commit Log hoặc pg_clog).
- Mục đích: Lưu trữ trạng thái của mỗi XID (ví dụ: đã commit, đang chạy, bị hủy).
- Hoạt động: Khi một giao dịch cần kiểm tra tính hiển thị của một hàng, nó tra cứu trạng thái của $\text{xmin}$ và $\text{xmax}$ trong pg_clog để biết liệu các giao dịch đó có thành công hay không.


