<pre>
PostgreSQL có giới hạn kích thước bản ghi (row) khoảng 8 KB (do page size là 8 KB mặc định). 

Nếu một giá trị cột lớn hơn, PostgreSQL sẽ tách giá trị đó ra ngoài main table và lưu trong một table phụ gọi là TOAST table.
- TEXT
- BYTEA
- JSONB
- XML
- Các cột VARCHAR rất dài

Mỗi bảng chính có tối đa một bảng TOAST đi kèm. Bảng này có 3 cột chính:
- chunk_id: Định danh cho dữ liệu TOAST.
- chunk_seq: Số thứ tự của đoạn dữ liệu (để ghép lại sau này).
- chunk_data: Dữ liệu thực tế đã được nén.

Khi dữ liệu được đẩy ra bảng TOAST, giá trị tại bảng chính không bị xóa sạch mà được thay thế bằng một TOAST Pointer (khoảng 18 bytes).
- Va_tag: Chứa OID (Object ID) của bảng TOAST tương ứng.
- Va_toastrelid: ID của hàng dữ liệu cụ thể trong bảng TOAST.
- Va_extsize: Kích thước thực tế của dữ liệu khi chưa nén.
</pre>

<pre>
TOAST và MVCC (Multi-Version Concurrency Control)
- Khi UPDATE một cột không thuộc TOAST trong một hàng, PostgreSQL tạo version mới của hàng đó nhưng vẫn dùng chung (re-use) các bản ghi cũ trong bảng TOAST.
- Điều này giúp tiết kiệm I/O cực lớn cho các bảng có cột dữ liệu "khủng" nhưng ít khi thay đổi nội dung cột đó.
</pre>
# **Cơ chế hoạt động**
<pre>
- Trước tiên, PostgreSQL sẽ thử nén dữ liệu (sử dụng pglz) để giảm dung lượng lưu trữ.
- Nếu dữ liệu vẫn quá lớn, PostgreSQL sẽ chuyển sang external storage.
</pre>
<pre>
**1. Nén dữ liệu TOAST với pglz**

Khi một row có cột lớn (ví dụ TEXT, BYTEA, JSONB) vượt quá ngưỡng TOAST (TOAST_TUPLE_TARGET, mặc định ~2 KB), PostgreSQL không tự động tách dữ liệu ra ngoài ngay.

Trước tiên, nó sẽ thử nén dữ liệu.

Cơ chế nén:
- Sử dụng pglz, một thuật toán nén nhanh, nhẹ, được phát triển nội bộ PostgreSQL.
- Nén chỉ áp dụng với dữ liệu > vài KB, vì nén dữ liệu rất nhỏ có thể tốn CPU hơn lợi ích về I/O.
- Nếu sau khi nén, dữ liệu dưới ngưỡng page size (~8 KB) → dữ liệu được giữ inline trong main table.

Ví dụ:

Cột TEXT dài 5 KB → nén xuống còn 1.8 KB → dữ liệu lưu trực tiếp trong row, không cần TOAST table.

Từ bản 14, bạn có thể chọn lz4 thay vì pglz.
- LZ4 nhanh hơn rất nhiều và tốn ít CPU hơn, dù tỷ lệ nén có thể thấp hơn một chút.
- Cách dùng: ALTER TABLE t1 ALTER COLUMN c1 SET COMPRESSION lz4;
</pre>
<pre>
**2. Chuyển sang external storage (TOAST table)**

Nếu nén xong vẫn > ngưỡng (~2 KB per chunk, và row lớn hơn 8 KB), PostgreSQL sẽ thực hiện external storage:

Chunk hóa dữ liệu:
- Dữ liệu được chia thành chunk ~2 KB.
- Mỗi chunk trở thành một row trong TOAST table.
- Main table chỉ lưu pointer/metadata tới TOAST chunks, gồm OID (Object ID) + sequence number.

Lưu TOAST table:
- TOAST table là table riêng được tạo tự động (nằm trong pg_toast.pg_toast_<oid>).
- PostgreSQL quản lý tự động: INSERT/UPDATE/DELETE trên cột lớn → TOAST table được cập nhật tương ứng.

Khi SELECT cột lớn: 
- PostgreSQL đọc pointer từ main table.
- Lấy tất cả chunk từ TOAST table → ghép lại → nếu cần nén, PostgreSQL sẽ giải nén chunk.
- Nếu chỉ SELECT các cột khác → TOAST chunks không bị load, giúp giảm I/O và sử dụng bộ nhớ.
</pre>
<pre>
**TOAST Table**

Mỗi table có thể có TOAST table riêng, tự động tạo khi cần.

TOAST table lưu:
- chunk data (dữ liệu cắt thành 2 KB mỗi chunk)
- OID tham chiếu (liên kết row table chính và các chunk)

TOAST table không trực tiếp truy cập trong SQL, PostgreSQL quản lý tự động.
</pre>

<pre>
Chọn STORAGE phù hợp (PLAIN, MAIN, EXTENDED, EXTERNAL) để cân bằng giữa hiệu suất và tiết kiệm không gian.

STORAGE PLAIN: 
- Không nén, không TOAST.
- Dữ liệu luôn lưu trực tiếp trong tuple chính.

STORAGE MAIN:
- Cố gắng lưu dữ liệu trực tiếp trong tuple chính.
- Nếu tuple quá lớn, sẽ TOAST dữ liệu chỉ khi cần thiết (chưa nén hoặc chia chunks).

STORAGE EXTENDED:
- Cho phép TOAST nén và chia chunks dữ liệu lớn.
- Đây là mặc định cho các cột TEXT, BYTEA, JSONB.

STORAGE EXTERNAL
- EXTERNAL giống MAIN, nhưng dữ liệu lớn không nén, chỉ TOAST khi cần.
</pre>

Ví dụ:

Giả sử bạn có một bảng documents với các cột như sau:

<img width="506" height="255" alt="image" src="https://github.com/user-attachments/assets/8184297a-3dee-43b8-b949-c38f5db978ea" />

<pre>
Bây giờ, chúng ta quyết định STORAGE để tối ưu hiệu năng.
- ALTER TABLE documents ALTER COLUMN content SET STORAGE EXTENDED;
- ALTER TABLE documents ALTER COLUMN summary SET STORAGE MAIN;
- ALTER TABLE documents ALTER COLUMN title SET STORAGE PLAIN;

Dữ liệu TOAST chỉ được giải nén khi nó thực sự được gọi trong câu lệnh SELECT.
- Nếu chỉ SELECT các cột nhỏ (không bị TOAST), PostgreSQL sẽ không bao giờ tốn công đọc hay giải nén bảng TOAST.
- Vì vậy, hãy tránh SELECT * trên các bảng có dữ liệu lớn.
</pre>
