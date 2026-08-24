# **MVCC**
<pre>
Câu hỏi: MVCC là gì và nó hoạt động như thế nào trong PostgreSQL?

MVCC (Multi-Version Concurrency Control)
- là cơ chế kiểm soát truy cập đồng thời
- cho phép nhiều người dùng đọc và ghi vào cơ sở dữ liệu cùng lúc mà không xung đột.

Trong các hệ thống dùng cơ chế Locking truyền thống:
- khi một tiến trình đang Ghi (Write), 
nó sẽ khóa hàng đó lại khiến tiến trình Đọc (Read) phải chờ và ngược lại
- Điều này tạo ra nút thắt cổ chai khi hệ thống có nhiều người dùng.

PostgreSQL giải quyết vấn đề này bằng MVCC với nguyên tắc:
- Readers don't block writers, and writers don't block readers.
</pre>

<pre>
Cách thức hoạt động: Tuples & Hidden Columns

Thay vì ghi đè lên dữ liệu cũ, Postgres lưu trữ nhiều phiên bản của cùng một hàng (gọi là các Tuples).

Để quản lý, mỗi Tuple có 2 cột ẩn:
- xmin: ID của Transaction (XID) tạo ra bản ghi này.
- xmax: ID của Transaction xóa hoặc cập nhật bản ghi này. 
Nếu xmax = 0, bản ghi vẫn đang có hiệu lực.

Lưu ý: Lệnh UPDATE thực chất là tổ hợp của DELETE (đánh dấu xmax vào bản ghi cũ)
và INSERT (tạo bản ghi mới với xmin mới).
</pre>

<pre>
Tính nhất quán qua Snapshot:
Khi một Transaction bắt đầu, nó chụp một Snapshot (ảnh chụp trạng thái hệ thống).
Ví dụ: Snapshot: 102:105:102,104
- 102: xmin
- 105: xmax
- 102,104: xip_list

Transaction chỉ nhìn thấy các bản ghi thỏa mãn:
- xmin đã được Commit trước khi Snapshot được tạo.
-  xmax trống hoặc thuộc về một Transaction chưa Commit (hoặc Commit sau khi Snapshot tạo).
Khi Transaction đọc đến một dòng (tuple), nó sẽ nhìn vào tag xmin gắn trên dòng đó và so sánh với Snapshot:
- Nếu tuple_xmin < Snapshot.xmin:
=> Tuple được hiển thị trong Transaction.
- Nếu tuple_xmin >= Snapshot.xmax
=> Đây là dữ liệu từ tương lai (tạo sau khi Snapshot chụp)
=> Tuple này không được hiển thị trong Transaction.
- Nếu Snapshot.xmin <= tuple_xmin < Snapshot.xmax:
+ Kiểm tra xem tuple_xmin có nằm trong xip_list không?
    + Nếu Có: Tức là nó đang chạy, chưa Commit 
    => Tuple này không được hiển thị trong Transaction.
    + Nếu Không: Tức là nó đã Commit xong trước khi Snapshot chụp 
    => Tuple được hiển thị trong Transaction.
</pre>

<pre>
Sự khác biệt về Isolation Level:
- Read Committed (Mặc định): 
Mỗi câu lệnh lấy một Snapshot mới.
- Repeatable Read: 
Cả Transaction chỉ dùng duy nhất một Snapshot từ lúc bắt đầu
=> dễ gây kẹt VACUUM nếu Transaction chạy quá lâu.
</pre>

<pre>
Ưu điểm và Hệ quả (Bloat & VACUUM)

Ưu điểm:
- Hiệu năng cực cao trong môi trường nhiều truy cập đồng thời (High Concurrency).

Vấn đề Bloat:
- Vì không ghi đè, các bản ghi cũ (Dead Tuples) vẫn nằm trên đĩa làm phình to dữ liệu.

Giải pháp:
- VACUUM: Tiến trình quét và thu hồi không gian từ các Dead Tuples.
- HOT Updates (Heap Only Tuple): Nếu cập nhật không liên quan đến cột có Index, Postgres sẽ tạo Tuple mới ngay trong cùng một trang dữ liệu để tối ưu hiệu năng và giảm tải cho VACUUM.

Hai trường hợp ngoại lệ (Vẫn gây chặn):
Dù MVCC giảm thiểu khóa, nhưng vẫn có 2 tình huống gây ra sự chờ đợi:

1. Ghi chặn Ghi (Write-Write Conflict):
- Hai Transaction cùng UPDATE một hàng.
- Người thứ hai phải đợi người thứ nhất Commit hoặc Rollback (Row-level lock).

2. Khóa tường minh (Explicit Locking):
- Khi dùng SELECT ... FOR UPDATE, người đọc chủ động đặt khóa ghi, khiến các tiến trình ghi khác phải chờ.

Mẹo cho bạn: 
- Khi trả lời, hãy nhấn mạnh rằng MVCC chính là lý do vì sao PostgreSQL xử lý các ứng dụng có lưu lượng truy cập cao (high concurrency) rất tốt nhưng cũng đòi hỏi DBA phải giám sát chặt chẽ tiến trình Autovacuum.
</pre>

<pre>
Giới hạn vật lý: Transaction ID Wraparound

Vì PostgreSQL sử dụng số nguyên 32-bit để định danh Transaction ID (XID), nên hệ thống chỉ có tối đa khoảng 4 tỷ ID.

Vấn đề:
- Trong cơ chế MVCC, Postgres so sánh các XID để biết dữ liệu nào "cũ" hay "mới".
- Nếu XID vượt quá giới hạn 4 tỷ, nó sẽ quay về số 0.
- Lúc này, một Transaction mới (XID thấp) sẽ nhìn các bản ghi cũ (XID cao) và hiểu lầm rằng đó là dữ liệu của "tương lai", dẫn đến việc toàn bộ dữ liệu cũ bỗng nhiên... biến mất (invisible).

Cơ chế vòng tròn:
- Để giải quyết, Postgres coi 2 tỷ ID là "quá khứ" và 2 tỷ ID là "tương lai".

Giải pháp (FREEZE):
- Tiến trình VACUUM đóng vai trò cực kỳ quan trọng ở đây.
- Nó sẽ thực hiện việc "Freeze" (đóng băng) các Tuple quá cũ bằng cách đánh dấu chúng bằng một XID đặc biệt (FrozenXID).
- Các bản ghi này sẽ được coi là "luôn luôn cũ" đối với mọi Transaction sau này.

Mẹo quản trị: 
- Nếu DBA để ID chạy quá gần ngưỡng 2 tỷ mà không VACUUM kịp, PostgreSQL sẽ tự động ngừng hoạt động (chuyển sang chế độ Read-only) để bảo vệ dữ liệu khỏi bị mất mát.
- Đây là tình huống "cấp cứu" mà mọi hệ thống lớn phải tránh.
</pre>


# **Vacuum**
<pre>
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

**Lệnh VACUUM thường đi kèm với ANALYZE**

Khi bạn chạy VACUUM ANALYZE, lệnh ANALYZE sẽ đi kèm để thu thập dữ liệu thống kê về phân phối dữ liệu trong các cột.
- Optimizer (Bộ tối ưu hóa): Dựa vào các thống kê này (như số lượng hàng, giá trị phổ biến nhất, độ lệch dữ liệu) để quyết định chọn kế hoạch thực thi (Execution Plan) nào là tốt nhất (ví dụ: dùng Index Scan hay Sequential Scan).
- Hệ quả: Nếu Vacuum chạy mà không có Analyze, thống kê sẽ bị lỗi thời (stale statistics), dẫn đến việc Optimizer chọn sai kế hoạch truy vấn, khiến hệ thống chậm đi đáng kể dù dữ liệu đã được dọn dẹp sạch.

**"Khi nào bạn nên dùng VACUUM FULL trong môi trường Production?"**
- Hạn chế tối đa việc dùng VACUUM FULL vì nó gây downtime. 
- Thay vào đó, tôi ưu tiên cấu hình Autovacuum linh hoạt cho từng bảng.
- Nếu bảng bị bloat quá nặng, tôi sẽ sử dụng các công cụ như pg_repack hoặc pg_squeeze để tái cấu trúc bảng mà không gây khóa (online reorganization)

**Mẹo:**
- dùng View pg_stat_user_tables để theo dõi khi nào Vacuum chạy lần cuối (last_autovacuum) và lượng rác hiện tại (n_dead_tup) để biết cấu hình của mình đã hiệu quả chưa.

**Autovacuum là gì? Bạn sẽ điều chỉnh những tham số nào nếu Autovacuum chạy quá chậm?**

Các tham số then chốt:
- autovacuum_vacuum_scale_factor: Tỷ lệ phần trăm dead tuples để kích hoạt vacuum.
- autovacuum_vacuum_cost_limit: Giới hạn "ngân sách" tài nguyên cho vacuum.
- autovacuum_vacuum_cost_delay: Thời gian nghỉ để tránh gây nghẽn I/O.
- maintenance_work_mem: Bộ nhớ cấp cho quá trình quét chỉ mục khi vacuum.

**Làm thế nào để kiểm tra một bảng đang có bao nhiêu "Dead Tuples"?**

Sử dụng view hệ thống pg_stat_all_tables. Cụ thể là cột n_dead_tup.

**Làm sao để giám sát tiến trình của một lệnh VACUUM đang chạy?**

Kiểm tra view pg_stat_progress_vacuum.

Nó cung cấp thông tin về giai đoạn (phase) hiện tại như scanning heap, vacuuming indexes, hay truncating heap.


**Khi nào bạn nên chạy VACUUM thủ công thay vì dựa hoàn toàn vào Autovacuum?**

Sau khi xóa một lượng lớn dữ liệu (Bulk Delete), trước khi tạo Index lớn,

hoặc khi phát hiện hiện tượng Bloat nghiêm trọng mà Autovacuum không xử lý kịp do cấu hình thấp.

**Bạn thấy Autovacuum đang chạy nhưng lượng Dead Tuples vẫn không giảm. Nguyên nhân có thể do đâu?**

Có một Long-running Transaction (giao dịch chạy quá lâu) đang giữ bản snapshot cũ.

Có một Replication Slot bị treo không phản hồi.

Có các Prepared Transactions (2PC) chưa được commit/rollback.

Ví dụ kịch bản:
- 10:00 AM: Mở một Transaction A (có thể chỉ là một lệnh SELECT lớn hoặc quên chưa COMMIT).
- 10:05 AM: Hàng loạt lệnh UPDATE ở các phiên bản khác tạo ra 1GB dead tuples.
- 10:10 AM: Auto-vacuum chạy. Nó muốn dọn 1GB kia.

Kết quả: VACUUM kiểm tra và thấy Transaction A vẫn đang chạy từ lúc 10:00. Nó không biết liệu Transaction A có cần đọc các bản ghi cũ kia không, nên nó bỏ qua (skip) việc dọn dẹp các bản ghi đó.

Cách kiểm soát và khắc phục:
- Sử dụng view pg_stat_activity để tìm các transaction chạy quá thời gian cho phép.
- Cấu hình idle_in_transaction_session_timeout: Tự động ngắt các kết nối "treo" quá lâu.
- Giám sát Bloat: Sử dụng các extension như pgstattuple để kiểm tra tỷ lệ "rác" trong bảng.

Mẹo cho bạn:
- Nhấn mạnh rằng bạn luôn ưu tiên điều chỉnh Autovacuum để nó chạy mượt mà thay vì để bảng bị Bloat rồi mới dùng đến VACUUM FULL, vì lệnh này gây gián đoạn dịch vụ rất lớn.

**Tóm tắt các giai đoạn của một tiến trình VACUUM**

Scan Heap: Quét các trang để tìm dead tuples.

Vacuum Index: Xóa các con trỏ trỏ tới dead tuples trong các Index.

Vacuum Heap: Giải phóng dead tuples trong bảng chính.

Truncate: Nếu phần cuối của file bảng là trống, thu hồi và trả lại cho OS (chỉ với Vacuum thường).

**Visibility Map là gì và nó giúp ích gì cho tiến trình Vacuum?**

Visibility Map (VM) là một cấu trúc dữ liệu lưu trữ dưới dạng file (có đuôi _vm) đi kèm với mỗi bảng dữ liệu (heap).

Mỗi trang (page) trong bảng sẽ được đại diện bởi 2 bit trong Visibility Map:

Bit 0 (all-visible):
- Nếu được bật, nghĩa là tất cả các tuple trong trang đó đều có thể nhìn thấy bởi tất cả các transaction hiện tại.
- Điều này đồng nghĩa với việc trang đó không chứa dead tuples.

Bit 1 (all-frozen):
- Nếu được bật, nghĩa là tất cả các tuple trong trang đó đã được "đóng băng" (frozen), giúp quá trình vacuum ngăn chặn XID wraparound nhanh hơn.

Vai trò đối với tiến trình VACUUM

Đây là "vũ khí" giúp Vacuum chuyển từ việc quét toàn bộ (Full scan) sang quét có chọn lọc:

Bỏ qua các trang sạch (Skip Pages):
- Khi VACUUM chạy, nó sẽ kiểm tra VM trước.
- Nếu một trang được đánh dấu là all-visible, Vacuum sẽ bỏ qua trang đó vì biết chắc chắn không có rác cần dọn.
- Điều này giúp giảm thiểu cực lớn tải trọng I/O, đặc biệt với các bảng dữ liệu khổng lồ (vài TB) nhưng ít thay đổi.

Tối ưu hóa Freezing:
- Trong các phiên bản Postgres gần đây, VM giúp tiến trình vacuum xác định nhanh các trang cần đóng băng XID mà không cần đọc lại toàn bộ dữ liệu, giúp ngăn chặn lỗi Wraparound hiệu quả hơn.

Ngoài việc giúp Vacuum, VM là yếu tố tiên quyết để tính năng Index-Only Scan hoạt động:

Bình thường, Index không chứa thông tin về việc một tuple có còn "sống" hay không (do MVCC).

Khi truy vấn, nếu Postgres thấy trang tương ứng trong Visibility Map được đánh dấu là all-visible, nó có thể lấy dữ liệu trực tiếp từ Index mà không cần tốn thêm một bước truy cập vào bảng chính (Heap fetch). Điều này giúp tăng tốc độ truy vấn lên gấp nhiều lần.

**Làm sao để biết VM có đang hoạt động tốt không?**

sử dụng extension pg_visibility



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

# **shared_buffers và work_mem**

shared_buffers
- Toàn bộ các tiến trình (backend processes) dùng chung
- Lưu trữ các data blocks (pages) được đọc từ đĩa hoặc các "dirty pages" chờ ghi xuống đĩa (Caching).
- Cấp phát ngay khi Database khởi động.

work_mem
- Cấp phát riêng cho từng thao tác trong một câu truy vấn của một session.
- Dùng cho các thao tác xử lý dữ liệu như: Sort, Hash Join, Distinct, Group By
- Cấp phát linh hoạt khi thực hiện truy vấn.

**Rủi ro khi thiết lập work_mem quá cao**

Cạn kiệt RAM hệ thống
- work_mem không phải là giới hạn cho mỗi user
- mà là giới hạn cho mỗi thao tác (node) trong một query plan
- Ví dụ: Một câu truy vấn có 4 thao tác Hash Join và Sort, nếu bạn set work_mem = 256MB, câu lệnh đó có thể ngốn tới 4 * 256MB = 1GB RAM
- Nếu có 100 kết nối đồng thời cùng chạy query tương tự, hệ thống sẽ cần 100GB RAM — con số dễ dàng vượt quá khả năng của server

OOM Killer (Out Of Memory):
- Khi RAM bị cạn kiệt, hệ điều hành (thường là Linux) sẽ kích hoạt cơ chế OOM Killer để bảo vệ hệ thống bằng cách "giết" các tiến trình đang chiếm dụng nhiều RAM.
- Nếu tiến trình PostgreSQL bị giết, database sẽ bị crash và phải thực hiện recovery khi khởi động lại, gây gián đoạn dịch vụ

Swap:
- Nếu RAM hết, OS có thể đẩy dữ liệu sang ổ đĩa (Swap).
- Điều này khiến hiệu năng giảm sút nghiêm trọng (thậm chí chậm hơn cả việc để Postgres tự dùng đĩa cho các thao tác sort).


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

**Đầu tiên là xác định nguyên nhân thật nhanh để tránh downtime**
- Bước 1: Sử dụng lệnh top hoặc htop để xác nhận xem CPU bị chiếm dụng bởi các tiến trình postgres (truy vấn bởi users) hay do hệ thống (tiến trình nền).
- Bước 2: Phân tích pg_stat_activity để tìm các câu lệnh đang ở trạng thái active và đã chạy lâu:

     SELECT pid, user, client_addr, query, now() - query_start AS duration
     FROM pg_stat_activity 
     WHERE state = 'active' ORDER BY duration DESC;

- Bước 3: Kiểm tra Khóa (Locks) thông qua view pg_locks. CPU có thể cao do các tiến trình đang chờ đợi nhau
- Bước 4: Xem autovacuum có đang hoạt động quá mức trên các bảng lớn hay không.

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


