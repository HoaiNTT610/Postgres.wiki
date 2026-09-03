# **WAL (Write-Ahead Logging)**
<pre>
Nguyên tắc chính:
- Trước khi thay đổi dữ liệu thực sự trên đĩa, tất cả các thay đổi phải được ghi vào WAL

Cấu trúc của WAL
- WAL trong PostgreSQL được lưu dưới dạng nhật ký nhị phân (binary log).
- Mỗi entry trong WAL được gọi là WAL record.

WAL record chứa:
- LSN (Log Sequence Number): định danh duy nhất cho từng record.
- Transaction ID: định danh transaction.
- Type of operation: INSERT, UPDATE, DELETE, etc.
- Data: nội dung thay đổi hoặc metadata cần thiết để replay.

File WAL:
- Được lưu trong thư mục: pg_wal (trước PostgreSQL 10: pg_xlog)
- Kích thước mặc định mỗi file: 16 MB (có thể thay đổi trong postgresql.conf với wal_segment_size)
</pre>

<pre>
WAL segment là một file vật lý trên disk trong thư mục pg_wal.
- Mặc định PostgreSQL chia WAL thành các file 16 MB (cấu hình wal_segment_size).
- WAL records được ghi liên tiếp vào WAL segment cho đến khi file đầy → tạo segment mới.
- WAL segment là tập hợp nhiều WAL records.

WAL segment đầy → PostgreSQL có thể:
- Tái sử dụng: ghi đè các WAL segment cũ đã không còn cần thiết.
- Xóa: nếu được archive thành công và không còn standby cần.

WAL segments luôn được quản lý theo circular buffer: không để pg_wal đầy → PostgreSQL tự động tái sử dụng cũ.
</pre>

<pre>
SELECT
- là read-only, không thay đổi dữ liệu
→ không ghi WAL.

INSERT:
1.Client gửi INSERT.
2.PostgreSQL tạo WAL record trong WAL buffer (memory).
3.Tuple mới được viết vào shared buffers (không ghi trực tiếp data files).
4. Khi transaction commit:
- Flush WAL buffer ra WAL file trên disk (fsync) → đảm bảo durability.
- Transaction commit thành công → trả client.
5. checkpoint hoặc background writer ghi Data pages(shared buffers) xuống data files(disk)
-> WAL xuất hiện: Bước 2 (ghi record vào buffer) + bước 4 (flush ra file).

UPDATE
UPDATE thực chất là INSERT + DELETE (MVCC) → cũng sử dụng WAL.
1.Client gửi UPDATE.
2.PostgreSQL:
- Tạo old tuple và new tuple.
- Ghi WAL record mô tả update vào WAL buffer.
- Cập nhật shared buffers (tạo new version của tuple, mark old version dead).
3.Khi commit: flush WAL buffer ra disk → đảm bảo update được durable.
4.Data files được ghi xuống disk sau đó (lazy write).
WAL xuất hiện: giống INSERT, nhưng record chứa thông tin old + new tuple.

DELETE
1.Client gửi DELETE.
2.PostgreSQL:
- Mark tuple là deleted trong shared buffers (MVCC, tuple vẫn tồn tại cho transaction khác).
- Ghi WAL record mô tả delete vào WAL buffer.
3.Khi commit: flush WAL buffer ra WAL file trên disk.
4.Tuple thực sự được loại bỏ trong data file khi vacuum chạy.
WAL xuất hiện: ghi record delete vào buffer + flush ra file lúc commit.

Lưu ý:
- WAL chỉ đảm bảo durability, consistency, không làm cho SELECT nhanh hơn.
- WAL hoạt động theo block/page, không theo transaction level → tối ưu I/O.
</pre>

## **WAL Archiving**

WAL Archiving là cơ chế lưu trữ các WAL segments từ thư mục pg_wal ra ngoài disk
<pre>
WAL Buffer
=> WAL Segment Files (Thư mục pg_wal)
=> WAL Archiving (Lưu trữ lịch sử)

1. WAL Buffer
Khi một transaction thay đổi dữ liệu
- các thay đổi này trước tiên được ghi vào WAL Buffer nằm trong Shared Memory (RAM).
Dữ liệu được ghi vào WAL Buffer:
+ ngay tại thời điểm thực hiện INSERT, UPDATE, hoặc DELETE
+ trước khi transaction đó thực sự được commit

2. WAL Segment Files (Thư mục pg_wal)
Dữ liệu từ Buffer sẽ được đẩy xuống đĩa (thư mục pg_wal) khi:
- giao dịch được COMMIT
- khi buffer đầy
- hoặc định kỳ bởi tiến trình WalWriter
- Trước khi một Data Page bị đẩy xuống đĩa
+ PostgreSQL tuân thủ quy tắc WAL-First.
+ Nếu một trang dirty Data Page trong Shared Buffers cần được ghi xuống đĩa (do Checkpoint hoặc Background Writer)
    ++ thì toàn bộ WAL records liên quan đến trang đó bắt buộc phải được đẩy từ WAL Buffer xuống pg_wal trước.

Dữ liệu từ WAL Buffer được ghi vào các file vật lý nằm trong thư mục pg_wal
- Các file này thường có kích thước cố định là 16MB

Recycle WAL Segment File
- Khi một file WAL cũ không còn cần thiết cho việc phục hồi sự cố (crash recovery), nó sẽ được:
TH1: nếu số lượng file WAL hiện tại chưa vượt quá cấu hình max_wal_size
+ đổi tên thay vì xóa đi
+ và ghi đè bằng dữ liệu mới
TH2: Nếu số lượng file đã quá nhiều cấu hình max_wal_size, 
+ xóa hẳn các file cũ thay vì đổi tên để tiết kiệm không gian đĩa

3. WAL Archiving
Sao chép các file WAL từ pg_wal sang vị trí an toàn khi:
- File đã đầy (16MB).
- Lệnh pg_switch_wal() được gọi thủ công.
- Archive_timeout chạm ngưỡng (giúp giảm thiểu rủi ro mất dữ liệu trên các hệ thống ít transaction).
Sau khi archived thành công:
- File gốc vẫn ở pg_wal cho đến khi:
+ Checkpoint xác nhận nó không còn cần cho Crash Recovery
+ và tuân theo hạn mức max_wal_size.
</pre>

<pre>
Vai trò của pg_wal và WAL bình thường
- PostgreSQL luôn ghi WAL vào thư mục pg_wal
- Không cần bật WAL archiving, WAL vẫn tồn tại trong pg_wal.
- pg_wal chứa các WAL segments hiện tại

Điều quan trọng: 
WAL trong pg_wal là tạm thời, PostgreSQL sẽ xóa hoặc tái sử dụng các WAL segments cũ khi:
- Đã checkpoint
- Không còn transaction cần WAL cũ
- Không có standby hoặc archiving giữ WAL

WAL Archiving là cơ chế copy các WAL segments từ pg_wal đến nơi lưu trữ lâu dài (disk khác, NAS, S3…).

Mục đích:
- Giữ toàn bộ lịch sử WAL để PITR
- Backup an toàn, phòng ổ đĩa bị đầy hoặc xóa WAL cũ trong pg_wal
- Nếu không bật archive, WAL cũ vẫn nằm trong pg_wal → nhưng sẽ bị xóa hoặc ghi đè theo vòng đời WAL.

Nói cách khác: 
- WAL luôn tồn tại trong pg_wal
- WAL Archiving chỉ là sao chép ra nơi khác để lưu trữ lâu dài.
</pre>

<pre>
Tại sao thư mục pg_wal đôi khi vẫn phình to?
Dù có Checkpoint, thư mục này vẫn có thể phình to nếu:
- WAL Archiving thất bại:
+ Nếu archive_command trả về lỗi (ví dụ: ổ cứng backup đầy, mất kết nối S3)
- Replication Slot bị treo:
+ Nếu một Standby server nhưng nó ngừng kết nối
+ Primary server sẽ giữ lại WAL để chờ Standby quay lại lấy dữ liệu.
- Transaction quá dài:
+ Một giao dịch BEGIN nhưng không COMMIT/ROLLBACK sẽ ngăn Checkpoint giải phóng các file WAL phát sinh sau đó.
</pre>

## **Full-Page Writes**

<pre>
Full-page writes: ghi toàn bộ data page vào WAL lần đầu tiên thay đổi sau checkpoint

Khi nào PostgreSQL ghi full-page
PostgreSQL đánh dấu mỗi page bằng LSN: page_lsn.
Khi một page được thay đổi:
- Nếu page_lsn < last checkpoint LSN
 → đây là lần đầu page thay đổi sau checkpoint
 → ghi full-page image vào WAL.
- Nếu page đã được thay đổi sau checkpoint
 → chỉ ghi delta (WAL record thông thường).

Lưu ý:
- full-page write chỉ xảy ra một lần sau mỗi checkpoint cho mỗi page.

Có thể bật/tắt:
- full_page_writes = on   # mặc định ON
- full_page_writes = off

Checkpoint: reset page LSN
 → page nào thay đổi sau checkpoint sẽ cần full-page write lần đầu.
</pre>

<pre>
Quy trình tổng quát

Bước 1: Transaction bắt đầu
- Client gửi câu lệnh: INSERT, UPDATE, DELETE.
- PostgreSQL bắt đầu transaction và chuẩn bị thay đổi trên shared buffers (memory).

Bước 2: Ghi WAL record
- Mỗi thay đổi tạo một WAL record.
- Chứa thông tin delta: tuple mới, old tuple, metadata.
- WAL record được ghi vào WAL buffer (shared memory).

Full-page write được kiểm tra:
- Nếu data page lần đầu thay đổi sau checkpoint, PostgreSQL copy toàn bộ page (8 KB) vào WAL.
- Nếu page đã được thay đổi sau checkpoint → chỉ ghi WAL record bình thường.

Bước 3: Data page cập nhật trong shared buffer
- Tuple mới/updated/deleted ghi vào shared buffer (memory).
- Chưa ghi ngay xuống disk → tối ưu hiệu năng.

Bước 4: Transaction commit
- PostgreSQL flush WAL buffer ra WAL segment trên disk (pg_wal).
- Đảm bảo durability trước khi trả commit thành công.
- Trả commit thành công cho client.

Important: 
- Lúc này, dữ liệu trong shared buffer có thể chưa ghi xuống disk
- nhưng nhờ WAL, crash recovery vẫn có thể restore.

Bước 5: Checkpoint (định kỳ)
- PostgreSQL định kỳ tạo checkpoint (mặc định mỗi 5 phút hoặc dựa trên max_wal_size).
- Checkpoint ghi tất cả shared buffers đã bẩn xuống data files trên disk.

Sau checkpoint:
- Page LSN được cập nhật → lần thay đổi tiếp theo sẽ kiểm tra full-page write.
- WAL segments cũ có thể được tái sử dụng hoặc xóa, nếu không cần cho replication hoặc archive.

Bước 6: WAL Archiving / Replication (tùy chọn)
- WAL segment có thể được sao chép ra nơi lưu trữ dài hạn (archive) → phục hồi PITR.
- Hoặc streaming replication → gửi WAL đến standby server.
</pre>
