# **MVCC**

**Câu hỏi: MVCC là gì và nó hoạt động như thế nào trong PostgreSQL?**

**Trả lời:**

MVCC là cơ chế kiểm soát truy cập đồng thời giúp nhiều người dùng có thể đọc và ghi vào cơ sở dữ liệu cùng một lúc mà không gây xung đột.

Nguyên tắc cốt lõi của MVCC trong Postgres là: 
- "Người đọc không chặn người ghi, và người ghi không chặn người đọc" (Readers don't block writers, and writers don't block readers).
- Thay vì khóa một bản ghi khi có thay đổi, Postgres sẽ tạo ra một phiên bản mới của bản ghi đó.

**Cách thức hoạt động: Tuples và Hidden Columns**

Mỗi hàng (row) trong một bảng PostgreSQL được gọi là một Tuple. Để quản lý các phiên bản, mỗi Tuple có hai cột ẩn quan trọng:
- xmin: Lưu trữ ID của Transaction (XID) đã chèn (INSERT) hoặc cập nhật (UPDATE) bản ghi này. Đây là thời điểm bản ghi bắt đầu "có hiệu lực".
- xmax: Lưu trữ ID của Transaction đã xóa (DELETE) hoặc cập nhật (UPDATE) bản ghi này. Nếu xmax bằng 0 (hoặc null), bản ghi vẫn đang có hiệu lực và chưa bị xóa.

Trong các hệ thống dùng cơ chế Locking truyền thống, khi một tiến trình đang ghi (Write), nó sẽ khóa hàng đó lại khiến tiến trình đọc (Read) phải chờ. 
- MVCC giải quyết vấn đề này như sau:
- Tính nhất quán của Snapshot: Khi một Transaction bắt đầu, nó sẽ chụp một "Snapshot" của hệ thống. Nó chỉ nhìn thấy những Tuple có:
- xmin đã được Commit trước khi Transaction này bắt đầu.
- xmax trống hoặc thuộc về một Transaction chưa Commit (hoặc Commit sau khi Snapshot được tạo).
- Kết quả: Khi một Transaction đang UPDATE (ghi), nó tạo ra version mới. Transaction đang SELECT (đọc) vẫn nhìn vào version cũ (dựa trên xmin/xmax). Hai bên hoạt động hoàn toàn độc lập, không ai phải chờ ai.

Dù giúp tăng hiệu năng cực lớn cho việc đọc/ghi đồng thời, MVCC dẫn đến một vấn đề là Bloat (phình to dữ liệu).
- Vì các phiên bản cũ (dead tuples) vẫn nằm trên ổ đĩa, Postgres cần tiến trình VACUUM để quét và giải phóng các không gian này cho dữ liệu mới.
- Nếu Transaction chạy quá lâu (Long-running transaction), nó sẽ giữ chân các xmax, khiến VACUUM không thể dọn dẹp, dẫn đến giảm hiệu năng hệ thống.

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