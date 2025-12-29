# **MVCC**

**Câu hỏi: MVCC là gì và nó hoạt động như thế nào trong PostgreSQL?**

**Trả lời:**

MVCC là cơ chế kiểm soát truy cập đồng thời giúp nhiều người dùng có thể đọc và ghi vào cơ sở dữ liệu cùng một lúc mà không gây xung đột.

Nguyên tắc cốt lõi của MVCC trong Postgres là: 
- Readers don't block writers, and writers don't block readers
- Thay vì khóa một bản ghi khi có thay đổi, Postgres sẽ tạo ra một phiên bản mới của bản ghi đó.

**Cách thức hoạt động: Tuples và Hidden Columns**

Mỗi hàng (row) trong một bảng PostgreSQL được gọi là một Tuple. Để quản lý các phiên bản, mỗi Tuple có hai cột ẩn quan trọng:
- xmin: Lưu trữ ID của Transaction (XID) đã chèn (INSERT) hoặc cập nhật (UPDATE) bản ghi này. Đây là thời điểm bản ghi bắt đầu "có hiệu lực".
- xmax: Lưu trữ ID của Transaction đã xóa (DELETE) hoặc cập nhật (UPDATE) bản ghi này. Nếu xmax bằng 0 (hoặc null), bản ghi vẫn đang có hiệu lực và chưa bị xóa.

**Bản chất của lệnh UPDATE (Insert + Delete)**

Trong Postgres, UPDATE thực chất là một lệnh DELETE (đánh dấu xmax) và một lệnh INSERT (tạo xmin mới) diễn ra đồng thời.
- Tuple cũ không bị ghi đè.
- Tuple mới được chèn vào một vị trí khác trong trang dữ liệu (hoặc trang mới).
- Điều này giải thích tại sao Index cũng bị ảnh hưởng khi UPDATE (vì Pointer của Index phải trỏ tới vị trí vật lý mới của Tuple).


**Trong các hệ thống dùng cơ chế Locking truyền thống, khi một tiến trình đang ghi (Write), nó sẽ khóa hàng đó lại khiến tiến trình đọc (Read) phải chờ.**

**Tính nhất quán của Snapshot trong PostgreSQL:**

Khi một Transaction thực hiện câu lệnh đầu tiên, nó lấy một Snapshot.
- Snapshot này chứa danh sách các Transaction đang hoạt động (active) tại thời điểm đó

Tác động của "Isolation Level" đến thời gian tồn tại của Snapshot:
- Read Committed (Mặc định): Mỗi câu lệnh trong Transaction lấy một Snapshot mới.
- Repeatable Read / Serializable: Toàn bộ Transaction chỉ dùng một Snapshot duy nhất từ lúc bắt đầu. Nếu bạn chạy một Transaction quá lâu ở mức này, nó chính là "thủ phạm" nguy hiểm nhất khiến VACUUM bị kẹt, vì nó cần giữ lại các bản ghi cũ để đảm bảo dữ liệu không thay đổi suốt quá trình nó chạy.

Transaction này chỉ nhìn thấy những Tuple có:
- xmin đã được Commit trước khi Transaction này bắt đầu.
- xmax trống hoặc thuộc về một Transaction chưa Commit (hoặc Commit sau khi Snapshot được tạo).

**Kết quả, MVCC giải quyết vấn đề truy cập đồng thời như sau:**
- Khi một Transaction đang UPDATE (ghi), nó tạo ra version mới.
- Transaction đang SELECT (đọc) vẫn nhìn vào version cũ (dựa trên xmin/xmax).
- Hai bên hoạt động hoàn toàn độc lập, không ai phải chờ ai.

**Sự khác biệt giữa Locking và MVCC**

Locking
- Khi có người Ghi: Khóa toàn bộ hàng/bảng. Người Đọc phải đợi cho đến khi Ghi xong.
- Khi có người Đọc: Có thể dùng Shared Lock, ngăn người khác Ghi.

MVCC
- Tạo ra version mới. Người Đọc vẫn đọc version cũ trên đĩa.
- Không dùng khóa trên dữ liệu. Người Ghi vẫn ghi bình thường.

**Dù giúp tăng hiệu năng cực lớn cho việc đọc/ghi đồng thời, MVCC dẫn đến một vấn đề là Bloat (phình to dữ liệu).**
- Vì các phiên bản cũ (dead tuples) vẫn nằm trên ổ đĩa, Postgres cần tiến trình VACUUM để quét và giải phóng các không gian này cho dữ liệu mới.
- Nếu Transaction chạy quá lâu (Long-running transaction), nó sẽ giữ chân các xmax, khiến VACUUM không thể dọn dẹp, dẫn đến giảm hiệu năng hệ thống.

**HOT Updates (Heap Only Tuple) - "Cứu cánh" cho Bloat**

Nếu một UPDATE không làm thay đổi cột nào có đánh Index, Postgres có thể thực hiện HOT Update:
- Nó sẽ tạo Tuple mới ngay trong cùng một Data Page với Tuple cũ.
- Nó không tạo thêm bản ghi mới trong Index.
- Điều này giúp giảm thiểu việc phình to dữ liệu (Bloat) và giảm tải cho VACUUM đáng kể.

**Mặc dù nói, các transaction trong MVCC không chặn lẫn nhau, nhưng vẫn có 2 trường hợp bạn cần phân biệt:**

TH1: Ghi chặn Ghi (Write-Write Conflict):
- Nếu Transaction A đang UPDATE hàng số 1 và chưa commit, Transaction B cũng muốn UPDATE hàng số 1, thì B phải chờ A.
- PostgreSQL vẫn dùng khóa (Row-level lock) để ngăn hai người cùng sửa một dữ liệu một lúc.

Khóa tường minh (Explicit Locking):
- Nếu bạn dùng lệnh SELECT ... FOR UPDATE, bạn đang chủ động yêu cầu Postgres: "Tôi muốn đọc nhưng hãy khóa hàng này lại để tôi chuẩn bị ghi".
- Lúc này, người đọc sẽ chặn người ghi.

Mẹo cho bạn: 
- Khi trả lời, hãy nhấn mạnh rằng MVCC chính là lý do vì sao PostgreSQL xử lý các ứng dụng có lưu lượng truy cập cao (high concurrency) rất tốt nhưng cũng đòi hỏi DBA phải giám sát chặt chẽ tiến trình Autovacuum.

# **Vacuum**

**Câu hỏi: Tiến trình Vacuum có vai trò gì? Sự khác biệt giữa VACUUM và VACUUM FULL?**

**Trả lời**

Do kiến trúc MVCC của PostgreSQL (không ghi đè dữ liệu mà tạo phiên bản mới), các bản ghi cũ sau khi bị DELETE hoặc UPDATE sẽ trở thành Dead Tuples (tuple "chết"). 
- Nếu không dọn dẹp, chúng sẽ gây ra vấn đề Bloat (phình to dữ liệu).

Tiến trình Vacuum có 3 vai trò cốt lõi:
- Dọn dẹp Dead Tuples: Đánh dấu không gian của các tuple chết là "trống" để PostgreSQL có thể tái sử dụng cho các dữ liệu mới (INSERT hoặc UPDATE sau này).
- Cập nhật Visibility Map: Giúp tăng tốc độ truy vấn bằng cách đánh dấu các trang (pages) chỉ chứa dữ liệu "sống", cho phép Index-only scans hoạt động hiệu quả.
- Chống Transaction ID (XID) Wraparound: Đóng băng (Freeze) các tuple cũ để tránh việc ID giao dịch bị lặp lại (wraparound), một lỗi có thể khiến database ngừng hoạt động để bảo vệ dữ liệu.

**So sánh VACUUM và VACUUM FULL**

VACUUM
- Quét các trang và đánh dấu vùng trống để tái sử dụng.
- Không giải phóng Disk
- Vẫn cho phép Read/Write đồng thời
- Tốc độ: Nhanh, chạy ngầm ổn định.

VACUUM FULL
- Viết lại toàn bộ bảng vào một tệp tin mới trên ổ đĩa.
- Giải phóng Disk: thu nhỏ kích thước tệp vật lý về mức tối thiểu
- Chặn hoàn toàn mọi truy cập khác
- Tốc độ: Rất chậm, tiêu tốn nhiều I/O và CPU.

**Tại sao cần cập nhật Thống kê (Statistics)**

Khi bạn chạy VACUUM ANALYZE, lệnh ANALYZE sẽ đi kèm để thu thập dữ liệu thống kê về phân phối dữ liệu trong các cột.
- Optimizer (Bộ tối ưu hóa): Dựa vào các thống kê này (như số lượng hàng, giá trị phổ biến nhất, độ lệch dữ liệu) để quyết định chọn kế hoạch thực thi (Execution Plan) nào là tốt nhất (ví dụ: dùng Index Scan hay Sequential Scan).
- Hệ quả: Nếu Vacuum chạy mà không có Analyze, thống kê sẽ bị lỗi thời (stale statistics), dẫn đến việc Optimizer chọn sai kế hoạch truy vấn, khiến hệ thống chậm đi đáng kể dù dữ liệu đã được dọn dẹp sạch.

**"Khi nào bạn nên dùng VACUUM FULL trong môi trường Production?"**
- Hạn chế tối đa việc dùng VACUUM FULL vì nó gây downtime. 
- Thay vào đó, tôi ưu tiên cấu hình Autovacuum linh hoạt cho từng bảng.
- Nếu bảng bị bloat quá nặng, tôi sẽ sử dụng các công cụ như pg_repack hoặc pg_squeeze để tái cấu trúc bảng mà không gây khóa (online reorganization)

# **Write-Ahead Logging (WAL)**

**Câu hỏi: Giải thích về Write-Ahead Logging (WAL). Tại sao nó quan trọng?**

**Trả lời:**

**Cơ chế hoạt động của WAL**

Theo nguyên tắc của WAL: "Mọi thay đổi đối với dữ liệu chỉ được thực hiện sau khi những thay đổi đó đã được ghi lại trong nhật ký và lưu trữ an toàn trên ổ đĩa."

Quy trình diễn ra như sau:
- Khi có một thay đổi (INSERT/UPDATE/DELETE), Postgres ghi thay đổi đó vào WAL Buffer trong bộ nhớ RAM.
- Khi giao dịch (Transaction) thực hiện lệnh COMMIT, nội dung từ WAL Buffer sẽ được đẩy xuống ổ đĩa vào các tệp WAL (nằm trong thư mục pg_wal).
- Dữ liệu thực tế trong các tệp dữ liệu chính (Data Files) có thể chưa được cập nhật ngay lúc đó. Nó sẽ được ghi sau bởi tiến trình Checkpointer hoặc Background Writer.

**Tại sao WAL lại quan trọng?**

A. Đảm bảo tính toàn vẹn (Durability - Chữ D trong ACID)
- Nếu hệ thống bị mất điện đột ngột, dữ liệu trong RAM (Shared Buffers) sẽ mất sạch. 
- Tuy nhiên, vì các thay đổi đã được ghi vào tệp WAL trên ổ đĩa trước khi báo "Commit thành công", dữ liệu đó coi như đã an toàn.

B. Khôi phục sau sự cố (Crash Recovery)
- Khi PostgreSQL khởi động lại sau một cú "crash":
- Hệ thống sẽ quét các tệp WAL và so sánh với các tệp dữ liệu chính.
- Nó thực hiện thao tác Redo: Áp dụng lại các thay đổi từ WAL mà chưa kịp ghi vào Data Files.
- Nó thực hiện thao tác Undo: Loại bỏ các thay đổi từ các giao dịch chưa được Commit hoàn tất.

C. Hỗ trợ Backup và Replication
- Point-in-Time Recovery (PITR): Bằng cách kết hợp một bản backup vật lý (Base Backup) và chuỗi các tệp WAL đã lưu trữ (Archived WALs), bạn có thể khôi phục database về bất kỳ thời điểm nào trong quá khứ.
- Streaming Replication: Postgres gửi trực tiếp các bản ghi WAL từ server Gốc (Primary) sang server Dự phòng (Standby) để đồng bộ dữ liệu theo thời gian thực.

**Các tham số cấu hình WAL mà DBA cần biết**
- wal_level: Quyết định lượng thông tin ghi vào WAL (minimal, replica, hoặc logical). Để làm Replication hoặc PITR, ít nhất phải để ở mức replica.
- max_wal_size / min_wal_size: Kiểm soát kích thước tối đa của thư mục pg_wal trước khi một tiến trình Checkpoint bị ép buộc xảy ra.
- archive_mode & archive_command: Dùng để đẩy các tệp WAL cũ ra một nơi lưu trữ an toàn (như S3 hoặc ổ đĩa khác) phục vụ cho việc khôi phục sau này.

**So sánh nhanh: WAL vs. Data Files**

WAL Files
- Ghi tuần tự (Sequential)
- Đảm bảo an toàn và phục hồi.
- Thời điểm ghi: Ngay khi Commit.

Data Files (Heaps/Indexes)
- Ghi ngẫu nhiên (Random access)
- Lưu trữ trạng thái hiện tại của dữ liệu.
- Thời điểm ghi: Khi có Checkpoint (định kỳ).

# **Slow Queries**

**Câu hỏi: Làm thế nào để xác định các truy vấn chậm (Slow Queries)?**

**Trả lời**

xác định truy vấn chậm qua 3 kênh chính:

Sử dụng pg_stat_statements (Khuyên dùng): 
- Đây là một module mở rộng (extension) cung cấp bảng thống kê toàn bộ các câu lệnh SQL đã thực thi.
- Ưu điểm: Cho biết tổng thời gian thực thi, số lần gọi, và lượng I/O của từng mẫu truy vấn.
- Câu lệnh: SELECT query, total_exec_time, calls FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;

Sử dụng Log File (log_min_duration_statement): 
- Cấu hình tham số này trong postgresql.conf (ví dụ: đặt là 250ms). 
- Mọi câu lệnh chạy lâu hơn mức này sẽ bị ghi vào log.
- Cách dùng: Phân tích file log bằng công cụ như pgBadger để có biểu đồ trực quan.

Sử dụng View pg_stat_activity: 
- Giúp xem các câu lệnh đang chạy ngay tại thời điểm hiện tại.
- Cách dùng: Tìm các query có trạng thái active và thời gian query_start đã lâu.

# **EXPLAIN**

**Câu hỏi: Sự khác biệt giữa EXPLAIN và EXPLAIN ANALYZE là gì?**

**Trả lời:**

Đây là công cụ để hiểu cách Optimizer (Bộ tối ưu hóa) làm việc:

EXPLAIN:
- Bản chất: Chỉ đưa ra kế hoạch dự kiến (Query Plan).
- Hoạt động: Nó không thực thi câu lệnh SQL, chỉ dựa trên số liệu thống kê hiện có để đoán chi phí (cost).
- Khi nào dùng: Khi muốn kiểm tra nhanh kế hoạch cho các câu lệnh nặng (như DELETE hoặc UPDATE hàng triệu dòng) mà không muốn làm thay đổi dữ liệu.

EXPLAIN ANALYZE:
- Bản chất: Đưa ra kế hoạch thực tế.
- Hoạt động: Nó thực sự chạy câu lệnh SQL, đo đạc thời gian thực tế (runtime) và lượng tài nguyên đã tiêu thụ.
- Khi nào dùng: Khi cần so sánh giữa dự đoán và thực tế để tìm ra nguyên nhân tại sao query chậm (ví dụ: do index bị hỏng hoặc thống kê sai).

# **Cấu hình Memory**

**Câu hỏi: Các tham số cấu hình (Memory) để tăng tốc Postgres?**

**Trả lời:**

Việc điều chỉnh RAM là yếu tố then chốt để Postgres hoạt động mượt mà:

shared_buffers:
- Vai trò: Lượng bộ nhớ dùng để lưu trữ dữ liệu (pages) đệm.
- Cấu hình: Thường đặt từ 25% đến 40% tổng RAM của hệ thống.

work_mem:
- Vai trò: Bộ nhớ cấp cho mỗi tác vụ sắp xếp (ORDER BY, DISTINCT) hoặc nối bảng (JOIN).
- Lưu ý: Nếu đặt quá thấp, Postgres sẽ phải ghi dữ liệu tạm xuống ổ đĩa (rất chậm).
- Nếu đặt quá cao cho quá nhiều kết nối, server có thể bị treo (OOM).

maintenance_work_mem:
- Vai trò: Bộ nhớ cho các tác vụ quản trị như VACUUM, CREATE INDEX, ALTER TABLE.
- Cấu hình: Nên đặt cao hơn work_mem vì các tác vụ này chạy ít thường xuyên nhưng cần tốc độ nhanh.

effective_cache_size:
- Vai trò: Một thông số "ước tính" cho Optimizer biết hệ thống có bao nhiêu bộ nhớ đệm (bao gồm cả RAM hệ điều hành).
- Tác dụng: Giá trị này càng cao, Optimizer càng ưu tiên chọn Index Scan thay vì Sequential Scan.
- Thường đặt khoảng 50% - 75% tổng RAM.

**Làm sao để biết work_mem đã đủ chưa?**
- kiểm tra log để tìm dòng chữ "temporary file"
- nếu thấy nó xuất hiện, nghĩa là work_mem đang quá nhỏ

# **HA & Scalability**

## **Phân biệt Replication Đồng bộ và Bất đồng bộ**

Trong PostgreSQL, sự khác biệt chính nằm ở thời điểm Primary (Server chính) báo xác nhận "Thành công" cho ứng dụng.

**Asynchronous Replication (Bất đồng bộ - Mặc định):**

Cơ chế: Primary ghi dữ liệu vào WAL cục bộ, báo thành công cho ứng dụng ngay lập tức, sau đó mới gửi dữ liệu WAL sang Standby.

Ưu điểm: Hiệu năng ghi cực nhanh (Low Latency). Nếu Standby gặp sự cố hoặc mạng chậm, Primary vẫn hoạt động bình thường.

Nhược điểm: Có rủi ro mất dữ liệu (Data Loss). Nếu Primary chết trước khi kịp gửi WAL sang Standby, dữ liệu đó sẽ biến mất.

**Synchronous Replication (Đồng bộ):**

Cơ chế: Primary gửi WAL sang Standby và đợi phản hồi xác nhận từ Standby rồi mới báo thành công cho ứng dụng.

Ưu điểm: Đảm bảo an toàn dữ liệu tuyệt đối (Zero Data Loss). Dữ liệu luôn tồn tại ở ít nhất 2 nơi.

Nhược điểm: Hiệu năng ghi bị chậm lại (Latency tăng cao) vì phải đợi mạng và đợi Standby ghi đĩa. Nếu Standby chết, Primary có thể bị "treo" không cho ghi tiếp.

Tóm lại: Đây là bài toán đánh đổi giữa Performance (Hiệu năng) và Durability (An toàn dữ liệu).

## **Streaming Replication**

Streaming Replication là cơ chế đồng bộ dữ liệu mặc định của Postgres từ phiên bản 9.0 trở đi.

**Cách thức vận hành:**

Một tiến trình gọi là WalSender trên Primary sẽ duy trì một kết nối TCP liên tục tới Standby.

Trên Standby, tiến trình WalReceiver sẽ kết nối tới Primary để yêu cầu dữ liệu.

Ngay khi có thay đổi trên Primary, dữ liệu nhật ký giao dịch (WAL) sẽ được "stream" (đẩy) trực tiếp qua kết nối TCP này.

Standby nhận được dữ liệu và ghi vào file WAL của nó, sau đó tiến trình Startup process sẽ thực thi (replay) các thay đổi đó vào Data Files của Standby để dữ liệu khớp với Primary.

**Lợi ích: **

Độ trễ (Replication Lag) rất thấp, thường chỉ tính bằng mili giây.

## **Auto-Failover**

Công cụ quản lý Failover tự động (Auto-Failover)

Streaming Replication của Postgres không có khả năng tự động nhận diện Primary chết để bầu Standby lên thay. 

Vì vậy, ta cần các công cụ quản lý:

**Patroni (Phổ biến nhất):**

Sử dụng một "nguồn tin cậy" (Distributed Configuration Store - DCS) như etcd hoặc Consul để quản lý trạng thái Cluster.

Patroni chạy như một bot giám sát bên cạnh mỗi instance Postgres. Nếu Primary chết, các instance còn lại sẽ tự bầu chọn (Leader Election) qua etcd và cấu hình lại hệ thống chỉ trong vài giây.

**repmgr (Replication Manager):**

Công cụ truyền thống, dễ cấu hình hơn Patroni nhưng khả năng tự động hóa và độ tin cậy trong các tình huống mạng chập chờn (Network Partition) không cao bằng.

**Pacemaker/Corosync:**

Giải pháp cấp độ hệ điều hành, quản lý Virtual IP (VIP). Phức tạp và khó bảo trì hơn nên hiện nay ít dùng cho Postgres so với Patroni.

**Làm thế nào để giảm Replication Lag trong hệ thống có lượng ghi cực lớn?**

Trả lời: 
- 1. Kiểm tra băng thông mạng giữa Primary và Standby. 
- 2. Tăng cấu hình max_wal_senders và max_replication_slots. 
- 3. Kiểm tra I/O trên Standby (nếu Standby ghi đĩa chậm, nó sẽ không kịp Replay WAL). 
- 4. Cân nhắc tách bớt các truy vấn READ nặng sang các Standby khác để giảm tải cho tiến trình phục hồi.


# **Connection Pooling**

**Câu hỏi: "Tại sao PostgreSQL cần PgBouncer? Khi nào nên dùng Session pooling vs Transaction pooling?"**

# **Security & Access Control**

**Câu hỏi: Bạn quản lý quyền truy cập trong Postgres như thế nào? Giải thích file pg_hba.conf.**

**pg_hba.conf:**
- Đây là lớp bảo vệ đầu tiên (Host-Based Authentication).
- Nó định nghĩa: Ai (User), Từ đâu (IP), Đến Database nào, Bằng phương thức nào (Trust, Password, Scram-sha-256).

**RBAC (Role-Based Access Control):**

Không nên cấp quyền trực tiếp cho user. 

Thay vào đó:
- Tạo các Role (ví dụ: readonly_role, readwrite_role).
- Gán quyền (GRANT) cho các Role đó.
- Gán User vào Role (GRANT readonly_role TO nguyen_van_a).

**Row-Level Security (RLS):**
- Đây là tính năng nâng cao, cho phép giới hạn người dùng chỉ được xem các dòng (rows) nhất định trong một bảng dựa trên tiêu chí nào đó (ví dụ: nhân viên chỉ thấy lương của chính mình).

# **Table Partitioning**

Câu hỏi: Khi nào bạn nên sử dụng Table Partitioning? Sự khác biệt giữa Declarative Partitioning và Inheritance-based Partitioning là gì?

Khi nào dùng:
- Khi bảng có kích thước cực lớn (thường > 100GB hoặc hàng tỷ dòng).
- Partitioning giúp tăng tốc độ truy vấn (nhờ Partition Pruning) và quản lý dữ liệu dễ hơn( ví dụ: xóa dữ liệu cũ bằng cách DROP một phân vùng thay vì lệnh DELETE nặng nề).

# **Sharding và Mở rộng quy mô (Scaling)**

**Câu hỏi: Làm thế nào để mở rộng PostgreSQL khi một server duy nhất không còn chịu tải nổi?**

Bạn cần phân biệt giữa hai hướng:

Vertical Scaling (Mở rộng dọc):
- Tăng CPU, RAM, SSD cho server hiện tại. Có giới hạn vật lý và chi phí tăng dần theo cấp số nhân.

Horizontal Scaling (Mở rộng ngang):
- Read Scaling: Sử dụng Read Replicas (Standby nodes) để san sẻ các câu lệnh SELECT. Kết hợp với Pgpool-II để tự động điều hướng đọc/ghi.
- Write Scaling (Sharding): Chia nhỏ dữ liệu ra nhiều server độc lập. PostgreSQL có thể dùng Foreign Data Wrappers (FDW) để liên kết các server này, hoặc sử dụng các giải pháp như Citus (extension biến Postgres thành hệ thống phân tán).

# **Indexes**

**Câu hỏi: Bạn có biết Partial Index và Covering Index (INCLUDE) không? Chúng giải quyết vấn đề gì?**

Partial Index (Index một phần):
- Chỉ đánh index trên một tập con của dữ liệu (ví dụ: WHERE status = 'active').
- Lợi ích: Giảm kích thước file Index, tăng tốc độ cập nhật dữ liệu vì không phải update index cho các dòng không thỏa mãn điều kiện.

Covering Index (Lệnh INCLUDE):
- Cho phép thêm các cột không phải khóa vào Index.
- Lợi ích: Cho phép thực hiện Index-Only Scan. Database lấy được mọi dữ liệu cần thiết ngay từ Index mà không cần tốn thêm bước đọc vào bảng (Heap), giúp tăng tốc truy vấn đáng kể.



# **Upgrade & Migration**

**Câu hỏi: Làm thế nào để nâng cấp PostgreSQL từ phiên bản 12 lên 16 với thời gian downtime tối thiểu?**

# **Monitoring**

**Câu hỏi: "Các chỉ số (metrics) quan trọng nhất bạn cần giám sát là gì?"**

Một DBA thực chiến sẽ tập trung vào:
- Transaction ID Age: Để tránh lỗi Wraparound (như đã nói ở phần trước).
- Replication Lag: Độ trễ giữa Primary và Standby (tính bằng bytes hoặc seconds).
- Buffer Cache Hit Ratio: Tỷ lệ dữ liệu được đọc từ RAM thay vì ổ đĩa (Nên > 95%).
- Dead Tuples / Bloat Percentage: Để biết khi nào Autovacuum đang bị quá tải.
- Connection Count: Để biết khi nào cần tăng cấu hình hoặc thêm PgBouncer.


# **Tình huống**

## **CPU vọt lên 100%**

**CPU vọt lên 100%, bạn sẽ làm gì?**

đầu tiên là xác định nguyên nhân thật nhanh để tránh downtime
- Bước 1: Kiểm tra từ tầng OS: Sử dụng lệnh top hoặc htop để xác nhận xem CPU bị chiếm dụng bởi các tiến trình postgres (user space) hay do hệ thống (system/iowait).
- Bước 2: Phân tích pg_stat_activity: Đây là công cụ quan trọng nhất. Tôi sẽ chạy truy vấn để tìm các câu lệnh đang ở trạng thái active và đã chạy lâu:

     SELECT pid, user, client_addr, query, now() - query_start AS duration
     FROM pg_stat_activity 
     WHERE state = 'active' ORDER BY duration DESC;

- Bước 3: Kiểm tra Khóa (Locks): CPU có thể cao do các tiến trình đang chờ đợi nhau. Tôi sẽ kiểm tra xem có truy vấn nào đang giữ khóa độc quyền và chặn các truy vấn khác hay không thông qua view pg_locks.
- Bước 4: Kiểm tra Tiến trình chạy nền: Xem autovacuum có đang hoạt động quá mức trên các bảng lớn hay không.

**Hướng xử lý nhanh:**
- Nếu do một vài query "xấu" (thiếu index): Sử dụng pg_terminate_backend(pid) để ngắt tạm thời và yêu cầu dev tối ưu lại.
- Nếu do lưu lượng tăng đột biến: Cân nhắc tăng tài nguyên hoặc giới hạn kết nối qua PgBouncer.

## **Database bị phình to (Bloat) quá mức dù đã chạy Auto-vacuum**

Bloat xảy ra khi không gian của các "dead tuples" không được giải phóng.
- Nếu Auto-vacuum không xử lý được, thường là do có thứ gì đó đang "giữ chân" nó.

Bước 1: Tìm "Kẻ giữ chân" (Prevention of Cleanup):

Long-running Transactions: 
- Một transaction mở quá lâu sẽ khiến Vacuum không thể dọn dẹp các bản ghi cũ hơn transaction đó. 
- Kiểm tra bằng:

     SELECT pid, xact_start, now() - xact_start AS duration 
      FROM pg_stat_activity WHERE state <> 'idle' ORDER BY 2;

Abandoned Replication Slots: 
- Nếu có một replication slot không hoạt động nhưng vẫn tồn tại, nó sẽ bắt Postgres giữ lại toàn bộ WAL và các phiên bản dữ liệu cũ.

Orphaned Prepared Transactions:
- Các giao dịch 2-phase commit bị "treo".

Bước 2: Đo lường mức độ Bloat
- Sử dụng các script như pgstattuple để biết chính xác bảng đang lãng phí bao nhiêu % dung lượng.

Bước 3: Xử lý triệt để (The Cure):

pg_repack (Khuyên dùng):
- Đây là công cụ tuyệt vời nhất.
- Nó cho phép xây dựng lại bảng và index theo cách "online", tức là không gây khóa bảng (vẫn cho phép Read/Write).

VACUUM FULL:
- Chỉ dùng nếu có thể chấp nhận downtime hoàn toàn, vì nó sẽ khóa chặt bảng.

Reindex:
- Nếu chỉ index bị bloat, chạy REINDEX TABLE CONCURRENTLY để xây dựng lại index mà không chặn ghi.

## **JSONB**

**Câu hỏi: Khi nào bạn nên dùng kiểu dữ liệu JSONB thay vì các cột truyền thống?**

Trả lời: 
- Dùng JSONB khi cấu dữ liệu thường xuyên thay đổi (schema-less)
- hoặc khi dữ liệu được nhận từ các API bên thứ ba mà ta không kiểm soát được cấu trúc.

Cảnh báo:
- Tuy nhiên, không nên lạm dụng.
- Các dữ liệu quan trọng, có quan hệ chặt chẽ và cần ràng buộc (Constraint) thì vẫn nên dùng các cột truyền thống (Integer, Varchar) để đảm bảo tính toàn vẹn và hiệu năng Index (B-Tree) tốt hơn.

## **bảng bị lỗi 'checksum failure' hoặc 'could not read block'**

**Câu hỏi: "Nếu bạn phát hiện một bảng bị lỗi 'checksum failure' hoặc 'could not read block', bạn sẽ xử lý thế nào?"**

Đây là tình huống ác mộng của DBA.

Cách ly:
- Ngắt kết nối ứng dụng nếu cần để tránh hỏng lây lan.

Kiểm tra tầng cứng:
- Xem log hệ điều hành (dmesg, syslog) để xác định có phải do lỗi ổ đĩa hay không.

Phục hồi: 
- Ưu tiên dùng PITR (Point-in-Time Recovery) để khôi phục lại từ bản backup sạch gần nhất.
- Nếu không có backup, cân nhắc dùng tool pg_checksums để kiểm tra hoặc thiết lập zero_damaged_pages = on (chấp nhận mất dữ liệu tại block hỏng để cứu các phần còn lại - đây là lựa chọn cuối cùng).

Phòng ngừa:
- Luôn bật data_checksums = on khi khởi tạo cluster (initdb).


