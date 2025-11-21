# **MVCC (Multi-Version Concurrency Control)**

MVCC là một phương pháp điều khiển đồng thời (concurrency control) đa-phiên bản: 
- hệ thống giữ nhiều phiên bản của mỗi hàng (row) dữ liệu để các giao dịch (transactions) có thể đọc và/hoặc viết mà tránh bị chặn nhau. 
- Ưu điểm chính: reads không chặn writes và writes không chặn reads (trong rất nhiều trường hợp)

**Cách hoạt động trong PostgreSQL**

Mỗi giao dịch trong PostgreSQL được gán một Transaction ID (XID). 

Mỗi hàng (tuple) có các trường metadata:
- xmin: Transaction ID (XID) tạo ra hàng đó
- xmax: Transaction ID “xoá” hoặc biến đổi hàng đó

Khi cập nhật (UPDATE):
- PostgreSQL không ghi đè trực tiếp phiên bản cũ mà tạo một phiên bản mới (tuple mới) 
- đánh dấu phiên bản cũ thành “dead” (chết) 
- phiên bản cũ còn tồn tại cho tới khi dọn dẹp (VACUUM) thực hiện. 

Giả sử transaction A tạo ra row  -- Transaction A, XID = 1

<img width="728" height="95" alt="image" src="https://github.com/user-attachments/assets/9b360ba8-6580-4dae-ba97-9e2490db41b4" />

Transaction B cập nhật row (UPDATE)

BEGIN;  -- Transaction B, XID = 2

UPDATE account SET balance = 150 WHERE id = 1;

COMMIT;

<img width="738" height="268" alt="image" src="https://github.com/user-attachments/assets/7c11f7cf-baee-42b1-a305-e30f6694872a" />


## **Snapshot và hiển thị dữ liệu**

Giao dịch bắt đầu sẽ nhìn vào một “snapshot” (ảnh chụp) của dữ liệu tại thời điểm đó và chỉ thấy các phiên bản hàng mà hợp lệ với snapshot đó. 

Khi một hàng được cập nhật trong khi có giao dịch khác đang đọc hàng đó:
- giao dịch đọc sẽ tiếp tục đọc phiên bản cũ
- còn giao dịch cập nhật sẽ tạo bản mới. 

Vì thế đọc không bị chặn cập nhật và ngược lại. 

Vì mỗi khi cập nhật dữ liệu, hàng sẽ được tạo một phiên bản mới: 
- nếu không dọn dẹp đúng cách có thể sinh ra nhiều “dead tuples” (hàng chết) khiến bảng/chỉ mục phình to và hiệu năng bị ảnh hưởng. 
- PostgreSQL dùng cơ chế VACUUM (và VACUUM FREEZE) để làm sạch những phiên bản không còn cần thiết và tránh rủi ro “transaction ID wraparound”

### **Isolation levels- snapshot**

PostgreSQL hỗ trợ ba mức độ cô lập cơ bản theo SQL standard:

Read Committed
- Mỗi truy vấn (query) chỉ nhìn thấy những dữ liệu đã được commit trước đó.
- Giữa các truy vấn trong cùng một transaction, dữ liệu có thể thay đổi (non-repeatable reads).
- mỗi query nhìn snapshot mới nhất đã commit → snapshot thay đổi theo query

Repeatable Read
- Transaction nhìn thấy một snapshot cố định của dữ liệu khi transaction bắt đầu.
- Các truy vấn sau trong transaction sẽ thấy dữ liệu giống nhau, không bị thay đổi bởi transaction khác.
- Tuy nhiên, vẫn có thể xảy ra phantom reads (xuất hiện thêm hàng mới do transaction khác insert).
- toàn bộ transaction nhìn snapshot cố định từ đầu transaction → đảm bảo repeatable reads.

Serializable
- Mức cao nhất, đảm bảo rằng kết quả transaction giống như thực hiện tuần tự từng transaction một (serial execution).
- PostgreSQL triển khai điều này thông qua Serializable Snapshot Isolation (SSI), tận dụng MVCC mà vẫn đảm bảo tính serializable.
- cũng dùng snapshot cố định, nhưng PostgreSQL theo dõi xung đột giữa các transaction để đảm bảo tính serializable → abort transaction nếu vi phạm

**Serializable Snapshot Isolation (SSI)**

SSI là cơ chế PostgreSQL dùng để đảm bảo serializability mà vẫn tận dụng snapshot isolation.

Nguyên lý:
- Transaction vẫn được chạy trên snapshot riêng (như Repeatable Read).
- PostgreSQL theo dõi các xung đột tiềm ẩn giữa các transaction.
- Nếu có nguy cơ vi phạm serializability, transaction bị abort để đảm bảo an toàn.

Ưu điểm:
- Không cần khóa nặng.
- Vẫn đảm bảo tính serializable như khi chạy tuần tự các transaction.

## **Những kiến thức liên quan tới MVCC**

### **Hot updates / HOT chains:**
- HOT update là một cơ chế tối ưu trong PostgreSQL giúp tránh phải cập nhật chỉ mục khi có thay đổi dữ liệu.

Khi bạn UPDATE một row:
- Nếu cột bị thay đổi không nằm trong bất kỳ chỉ mục nào, PostgreSQL có thể lưu trữ bản mới trong same page (trang dữ liệu) mà không cần tạo entry mới trong index.
- Mục tiêu: giảm I/O và bloat trong index, tăng hiệu năng

Điều kiện để HOT update xảy ra
- Cột thay đổi không nằm trong bất kỳ chỉ mục nào.
- Row gốc và row mới còn trống trong cùng một page để lưu tuple mới.
- Transaction không vi phạm các ràng buộc khác (như unique constraints).

Nếu thỏa điều kiện này, PostgreSQL sẽ:
- Tạo HOT chain: một chuỗi các phiên bản của tuple trong cùng một page.
- Index không cần cập nhật, chỉ cần follow pointer từ row cũ → row mới khi tìm kiếm.

### **XID wraparound:**

**Cơ chế XID trong PostgreSQL**
- Mỗi transaction được gán một Transaction ID (XID), 32-bit.
- Giá trị XID tăng dần: 1, 2, 3, …, 4,294,967,295 (2³²−1) rồi wraparound về 0.
- XID dùng để quản lý MVCC: xmin/xmax trong mỗi row.

Vấn đề:
- Nếu có hơn 2^32 transaction mà không dọn dẹp dữ liệu cũ, XID sẽ wraparound 
- các row cũ bị hiểu nhầm là row mới

PostgreSQL tránh bằng cơ chế autovacuum: 
- dọn các row dead
- cập nhật freeze XID.

Ví dụ: dữ liệu hiện tại của bảng:

<img width="649" height="169" alt="image" src="https://github.com/user-attachments/assets/e373e22e-fb44-4047-95f5-861c3332d79e" />

Đã đạt giới hạn của Transaction ID (XID)

Nếu phát sinh các transaction mới => XID sẽ wraparound về 0

<img width="596" height="166" alt="image" src="https://github.com/user-attachments/assets/251cdecf-8296-4a24-ac9d-2365969f6da6" />



**Phụ chỉ mục và version chaining:** 
- Khi phiên bản mới được tạo, chỉ mục có thể vẫn trỏ tới phiên bản cũ hoặc tới chuỗi các phiên bản, nên truy vấn có thể phải tìm đúng phiên bản hợp lệ theo snapshot.

### **Cấu trúc tuple trong heap (Heap tuple)**

Mỗi bản ghi vật lý (tuple) trong heap có header chứa metadata hệ thống: 
- xmin (XID của transaction tạo tuple), 
- xmax (XID của transaction xóa/khóa/supersede tuple), 
- cùng các infomask/hint bits (ví dụ: đã được đánh dấu committed/aborted/hashint) và các cờ khác. 
- Visibility của một tuple so với một snapshot được quyết định bằng xmin/xmax kết hợp với thông tin commit trong CLOG/pg_xact và các hint bits. 

Hint bits: 
- để tránh phải truy vấn CLOG quá thường xuyên, 
- khi backend đọc thấy một XID đã commit/aborted nó có thể viết “hint bit” vào header để cho lần sau không cần tra CLOG nữa.
- Nhưng hint bit là tối ưu hóa không thay đổi semantic.

**Dead tuple & bloat:**
- Khi hàng bị cập nhật nhiều lần, các phiên bản cũ trở thành dead tuples; 
- nếu VACUUM không chạy hoặc bảng lớn, sẽ có “bloat” (phình bảng) và chỉ mục lớn chậm.

### **Quy tắc visibility**

### **Visibility Map & Index-only scans**

Visibility Map (VM) lưu 2 bit cho mỗi page: all-visible và all-frozen. 

**All-Frozen Bit**
- Bit này trong visibility map đánh dấu page mà tất cả các tuple đã được freeze.
- Freeze là quá trình convert các XID cũ sang FrozenXID để tránh transaction ID wraparound.

Lợi ích:
- Autovacuum có thể skip page này.
- Giảm overhead khi scan table.

**All-Visible Bit**
- Bit này trong visibility map đánh dấu page mà tất cả tuple đều visible với tất cả transaction hiện tại.

Lợi ích:
- Sequential scan có thể bỏ qua kiểm tra visibility của tuple → tăng tốc scan.

VM cho biết page nào “all-visible”, giúp scan index-only:
- Nếu bit all-visible = 1, PostgreSQL không cần fetch heap page.
- Nếu bit = 0, phải đọc heap để kiểm tra visibility (tại transaction snapshot hiện tại).

**VACUUM và ANALYZE sử dụng VM**

VACUUM:
- Nếu all-visible = 1 → page không có tuple chết → skip.
- Nếu all-frozen = 1 → page không cần freeze nữa → skip.

ANALYZE:
- Có thể dùng VM để chỉ scan page có dữ liệu mới → tiết kiệm thời gian.
- VM giúp tăng hiệu năng đáng kể cho maintenance operations.

**Hint bits + VM**

Hint bits: nằm trong heap page, đánh dấu tuple đã visible cho tất cả các transaction cũ → giảm kiểm tra visibility.

Kết hợp VM + hint bits:
- VM = tất cả các page đều visible → index-only scan skip heap.
- Hint bits giúp xác nhận từng tuple visible nhanh mà không phải WAL.

**VACUUM, FREEZE, và XID wraparound** — cơ chế bảo trì thiết yếu

Vì mỗi UPDATE/DELETE sinh phiên bản cũ (dead tuple), PostgreSQL dùng VACUUM để: 
- (1) giải phóng không gian, 
- (2) cập nhật visibility map, 
- (3) freeze các XID cũ để tránh wraparound. 

Vacuum có cơ chế autovacuum chạy tự động theo threshold. 

Freeze: 
- khi một tuple có xmin rất cũ (đến ngưỡng), VACUUM sẽ set xmin thành FrozenXID (đại diện là “always-visible”) để không còn phụ thuộc vào XID cũ nữa. 
- Nếu không làm kịp, XID sẽ “wrap around” (vòng) và gây mất dữ liệu/consistency. 
- Bạn có thể kiểm tra age(relfrozenxid) trong pg_class để xem mức độ gần wraparound

### **Freeze Map (FM)**

- Page nào đã “frozen” hoàn toàn thì được đánh dấu
- giúp VACUUM skip page mà không cần đọc heap

**Tại sao đã có FM nhưng vẫn có All-Frozen bit trong VM như nào**

All-Frozen bit trong VM tồn tại để VACUUM check nhanh mà không cần truy FM hoặc heap.

Cụ thể:

VACUUM đọc VM → xem All-Frozen bit.
- Nếu 1 → toàn bộ page đã frozen → skip page.
- Nếu 0 → cần đọc heap page để freeze các tuple → có thể cập nhật FM sau khi freeze xong.

Như vậy, VM All-Frozen bit giúp VACUUM giảm I/O, còn FM là cơ chế chính để quản lý trạng thái freeze lâu dài.

Về mặt ý nghĩa: nếu page có trong FM thì All-Frozen bit trong VM cũng bằng 1
- Tuy nhiên: FM và VM All-Frozen bit không luôn đồng bộ 100% 
- Bởi vì : Cập nhật VM và FM diễn ra độc lập

### **MultiXact (Multi-transaction IDs)** 

**Tại sao PostgreSQL cần MultiXact?**

Một ví dụ minh họa:
- Transaction A thực hiện SELECT ... FOR SHARE trên một row.
- Transaction B cũng thực hiện SELECT ... FOR SHARE trên cùng row.
- Cả hai transaction này đều giữ shared locks trên row đó. 
- PostgreSQL không thể chỉ gán 1 XID duy nhất cho row được, vì hiện tại có nhiều transaction liên quan.
- Đây là lúc MultiXact phát huy tác dụng: nó tạo một MultiXactID gộp tất cả các XID đang giữ khóa trên row đó.

MultiXact trong PostgreSQL được lưu trữ trong 2 cấu trúc dữ liệu chính:
- MultiXactMembers: danh sách các transaction IDs tham gia trong một MultiXactID.
- pg_multixact: hệ thống lưu trữ thông tin MultiXactID.


### **Old Snapshot Threshold**

Cơ chế để giới hạn các snapshot “quá cũ” gây bloat.

Ngăn long-running SELECT giữ snapshot quá lâu

Cho phép vacuum reclaim tuple sớm hơn

Gần giống như "optimistic garbage collection"

### **SLRU Subsystem**

Nơi thực sự lưu trữ commit state của XID.

Gồm các module:

CLOG / pg_xact — trạng thái commit/abort

pg_subtrans — parent transaction (subtransactions)

pg_multixact — MultiXact cho share locks

pg_notify — async notifications

pg_serial — dùng cho SSI

Đây là phần MVCC deepest-level vì nó là “layer dưới hint bits”.

### **Subtransactions và abort/cascade logic**

MVCC phải reasnol vì subtrans rất phức tạp.

Khi dùng savepoint

Subtrans có XID riêng

Visibility xuyên subtrans/cascade

Errors khi subtrans overflow (too many subtransactions)

9. MultiXactId (share locks / key share)

Postgres không dùng XID cho row-locks kiểu “shared lock”.

MultiXact = (một tập XID)

xmax có thể là multi-xact

locking conflicts trong UPDATE/DELETE

vacuum multi-xacts

autovacuum cutoff liên quan MXID

Nếu không hiểu multi-xact → rất khó debug deadlock/write conflicts.

10. WAL interactions with MVCC

MVCC không thể tách rời WAL:

WAL logging tuple insert/update/delete

Full page write & hint bits

FPW không log hint bits

How WAL ensures MVCC correctness

WAL replay và tuple visibility trong recovery mode (hot standby)

11. HOT pruning vs VACUUM pruning

Khác nhau cực quan trọng nhưng 99% tài liệu không nói rõ:

Pruning chỉ xảy ra khi page được đọc

VACUUM chỉ reclaim chứ không prune HOT chain

VACUUM có thể bỏ qua page nếu bit all-visible = 1

HOT-pruning tạo nhiều anomaly thú vị về fragmentation

### **Dead tuple recycling (Free Space Map – FSM)**

PostgreSQL không reuse tuple space trực tiếp, mà:

Tách biệt FSM

update/insert chọn page phù hợp từ FSM

Vì sao VACUUM + FSM giúp giảm bloat

Not MVCC theo định nghĩa hẹp, nhưng liên quan trực tiếp đến versioning.

### **Index Tuple Visibility Rules**

Concept quan trọng nhưng ít người biết.

Index entries luôn trỏ vào heap tuple head

Tuple có thể dead nhưng index entry vẫn tồn tại

VACUUM phải cleanup index bằng index vacuum

Index-only scan phụ thuộc VM

Index bloat liên quan MVCC dead versions

### **Transaction Snapshots Internals**

Snapshot có các thành phần:

xmin, xmax

xip array (danh sách active XIDs)

subxip array

epoch + XID wraparound logic

Special snapshots: historic snapshots (MVCC timetravel)


<img width="1013" height="678" alt="image" src="https://github.com/user-attachments/assets/45816f99-2e98-4206-a6b4-8f2b35f4ea6b" />


# **LOCK**

Default PostgreSQL sử dụng MVCC
- PostgreSQL luôn dùng MVCC để quản lý concurrency.
- Nghĩa là: Default sẽ không sử dụng Lock

Nhờ MVCC:
- Readers không block writers
- Writers không block readers
- Điều này giúp database có throughput cao khi nhiều transaction đọc/ghi cùng lúc.

Nhưng MVCC không tránh được Lost Update: Nếu 2 transaction cùng đọc một row, tính toán dựa trên giá trị đó, rồi update:
- MVCC sẽ tạo ra nhiều version row
- Nhưng nếu không có lock, các update có thể ghi đè lẫn nhau → lost update.

Ví dụ: table products với số lượng tồn kho:

<img width="216" height="58" alt="image" src="https://github.com/user-attachments/assets/42704efa-466b-4f5c-816a-3d60929652e2" />

## **Kịch bản 1: MVCC with no Lock hint**

<img width="717" height="554" alt="image" src="https://github.com/user-attachments/assets/63a175cc-4e5c-4474-bf8f-117c6739c2fe" />

Cả hai khách hàng đều mua thành công:
- nhưng tồn kho cuối cùng là 4
- trong khi thực tế đã bán 2 sản phẩm
- Tồn kho đúng phải là 3

## **Kịch bản 2: MVCC with Lock hint**

### **Sử dụng SELECT ... FOR UPDATE**

<img width="713" height="648" alt="image" src="https://github.com/user-attachments/assets/656a03d2-7304-4fd1-94e9-f1d272f4ebf0" />

Cả hai khách hàng đều mua thành công, và tồn kho cuối cùng là 3

### **SELECT ... FOR SHARE**

dùng để đọc dữ liệu đồng thời nhưng đồng thời khóa row cho các transaction khác.

Nó cho phép nhiều transaction đọc row cùng lúc nhưng ngăn các transaction khác thực hiện UPDATE/DELETE trên row đó cho đến khi transaction hiện tại commit/rollback

<img width="471" height="233" alt="image" src="https://github.com/user-attachments/assets/3d97ae2d-1996-42f5-92c3-fd1e18fd3344" />

Bước 1: Transaction A giữ shared lock

<img width="386" height="110" alt="image" src="https://github.com/user-attachments/assets/6f87b58b-3c90-414f-94ec-282cada28dda" />

Transaction A có thể đọc dữ liệu nhưng không thể update người khác khi còn active.

Bước 2: Transaction B cũng giữ shared lock

<img width="406" height="109" alt="image" src="https://github.com/user-attachments/assets/0b7b07b0-558a-4ae7-a270-0ca2d3ea3f47" />

Cả A và B cùng giữ shared lock, không cản trở nhau.

PostgreSQL tạo MultiXactID đại diện cho cả 2 transaction trên row này.

Bước 3: Transaction C muốn update row

<img width="493" height="111" alt="image" src="https://github.com/user-attachments/assets/6e71dd97-235d-41c0-8a13-16f06e79c632" />

Exclusive lock của C bị chặn vì row đang được MultiXact giữ khóa share.

### **FOR NO KEY UPDATE**

### **FOR KEY SHARE**

### **Skipping Locked Rows**

Đối với một số tác vụ xử lý hàng đợi (queue processing) hoặc xử lý hàng loạt, bạn có thể muốn xử lý các hàng chưa bị khóa và bỏ qua các hàng hiện đang được xử lý bởi giao dịch khác

SELECT * FROM job_queue WHERE status = 'pending' ORDER BY priority DESC FOR UPDATE SKIP LOCKED LIMIT 1;

Lệnh này sẽ chọn hàng đầu tiên có trạng thái pending.

Nếu hàng đó đang bị khóa bởi một giao dịch khác, PostgreSQL sẽ bỏ qua nó thay vì chờ (blocked).

Điều này rất hữu ích trong kiến trúc Microservices hoặc Workers đa luồng
- nơi nhiều tiến trình muốn lấy các công việc khác nhau từ cùng một hàng đợi mà không bị chặn lẫn nhau.

Tóm lại:
- khóa cấp hàng (như FOR UPDATE) 
- hoặc cấp độ cô lập cao hơn (SERIALIZABLE) là cần thiết để xử lý các xung đột GHI-GHI và ngăn chặn Lost Update.

### **NOWAIT**

Thay vì chờ lock giải phóng, transaction sẽ báo lỗi ngay lập tức nếu row bị khóa.

Ví dụ: SELECT * FROM accounts WHERE id=1 FOR UPDATE NOWAIT;

