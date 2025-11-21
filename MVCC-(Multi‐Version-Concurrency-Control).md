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

Nếu page được đánh dấu all-visible:
- thì index-only scan có thể trả kết quả mà không cần truy heap để kiểm tra visibility => tăng tốc index-only scans. 
- VM được cập nhật bởi VACUUM và các truy vấn khi phù hợp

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

### **MultiXact (Multi-transaction IDs)** 
— khi nhiều tx lock cùng row
- Khi nhiều transaction cùng giữ lock trên cùng một row (ví dụ share locks), PostgreSQL tạo một MultiXact ID; 
- thay vì ghi một XID đơn vào xmax, nó ghi MultiXact ID. 
- Cấu trúc MultiXact lưu danh sách tất cả XID kèm loại lock. 
- Cần chú ý: multi-xact có thể gây bloat riêng (multixact member files) và cũng cần VACUUM để dọn dẹp

**1. Transaction ID Wraparound & Freeze Mechanics**

All-Frozen Bit
- Bit này trong visibility map đánh dấu page mà tất cả các tuple đã được freeze.
- Freeze là quá trình convert các XID cũ sang FrozenXID để tránh transaction ID wraparound.

Lợi ích:
- Autovacuum có thể skip page này.
- Giảm overhead khi scan table.

All-Visible Bit
- Bit này trong visibility map đánh dấu page mà tất cả tuple đều visible với tất cả transaction hiện tại.

Lợi ích:
- Sequential scan có thể bỏ qua kiểm tra visibility của tuple → tăng tốc scan.


**2. Visibility Map (VM)**

VM là một cấu trúc dữ liệu giúp PostgreSQL biết page nào trong table là “tất cả các tuple đều visible” hoặc “tất cả các tuple đã frozen”, mà không cần phải đọc cả heap page.

Mỗi page của table có 2 bits trong VM:

all-visible bit

Bật khi tất cả các tuple trong page đều visible cho tất cả các transaction.

Mục đích: index-only scan có thể skip đọc heap page.

all-frozen bit

Bật khi tất cả tuple trong page đã frozen, tức là tuple đã được vacuum/freeze.

Mục đích: giúp VACUUM tránh phải scan page nếu đã frozen.

VM được lưu ngoài heap, trên disk dưới dạng bản đồ bitmap, mỗi bit tương ứng một heap page.

Index-only scans + VM

Index-only scan chỉ cần đọc index để lấy dữ liệu, không cần đọc heap nếu biết tất cả tuple đã visible.

VM cho biết page nào “all-visible”, giúp scan index-only:

Nếu bit all-visible = 1, PostgreSQL không cần fetch heap page.

Nếu bit = 0, phải đọc heap để kiểm tra visibility (tại transaction snapshot hiện tại).

VACUUM và ANALYZE sử dụng VM

VACUUM:

Nếu all-visible = 1 → page không có tuple chết → skip.

Nếu all-frozen = 1 → page không cần freeze nữa → skip.

ANALYZE:

Có thể dùng VM để chỉ scan page có dữ liệu mới → tiết kiệm thời gian.

VM giúp tăng hiệu năng đáng kể cho maintenance operations.

Hint bits + VM = tối ưu lớn

Hint bits: nằm trong heap page, đánh dấu tuple đã visible cho tất cả các transaction cũ → giảm kiểm tra visibility.

Kết hợp VM + hint bits:

VM = tất cả các page đều visible → index-only scan skip heap.

Hint bits giúp xác nhận từng tuple visible nhanh mà không phải WAL.



3. Freeze Map (FM)

Ít người biết hơn visibility map.

Page nào đã “frozen” hoàn toàn thì được đánh dấu

Giảm chi phí VACUUM về sau

giúp VACUUM skip page mà không cần đọc heap

4. HOT Updates (Heap-Only Tuple Update)

Công nghệ giảm index bloat và tăng write throughput.

Update không phải luôn tạo index entries

Tạo "HOT chains" trong cùng page

Index pointers chỉ trỏ đến head tuple

Pruning logic để chặt các chain dài

Page pruning vs VACUUM vs autovacuum

5. Old Snapshot Threshold

Cơ chế để giới hạn các snapshot “quá cũ” gây bloat.

Ngăn long-running SELECT giữ snapshot quá lâu

Cho phép vacuum reclaim tuple sớm hơn

Gần giống như "optimistic garbage collection"

6. Serializable Snapshot Isolation (SSI)

PostgreSQL implement SSI chứ không dùng locking truyền thống.

SIREAD locks

Dependency graph giữa transactions

Dangerous structures (rw-conflicts)

Serialization failures (40001 ERROR)

Vì sao SSI hiệu quả hơn 2PL

7. SLRU Subsystem

Nơi thực sự lưu trữ commit state của XID.

Gồm các module:

CLOG / pg_xact — trạng thái commit/abort

pg_subtrans — parent transaction (subtransactions)

pg_multixact — MultiXact cho share locks

pg_notify — async notifications

pg_serial — dùng cho SSI

Đây là phần MVCC deepest-level vì nó là “layer dưới hint bits”.

8. Subtransactions và abort/cascade logic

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

12. Dead tuple recycling (Free Space Map – FSM)

PostgreSQL không reuse tuple space trực tiếp, mà:

Tách biệt FSM

update/insert chọn page phù hợp từ FSM

Vì sao VACUUM + FSM giúp giảm bloat

Not MVCC theo định nghĩa hẹp, nhưng liên quan trực tiếp đến versioning.

13. Index Tuple Visibility Rules

Concept quan trọng nhưng ít người biết.

Index entries luôn trỏ vào heap tuple head

Tuple có thể dead nhưng index entry vẫn tồn tại

VACUUM phải cleanup index bằng index vacuum

Index-only scan phụ thuộc VM

Index bloat liên quan MVCC dead versions

14. Transaction Snapshots Internals

Snapshot có các thành phần:

xmin, xmax

xip array (danh sách active XIDs)

subxip array

epoch + XID wraparound logic

Special snapshots: historic snapshots (MVCC timetravel)

15. Heap rewrites và MVCC

Lệnh nào rewrite heap?

VACUUM FULL

ALTER TABLE … SET TABLESPACE

CLUSTER

pg_repack

Tạo XID mới hoàn toàn, ảnh hưởng hint bits, visibility map…

16. Replication và MVCC

Logical replication:

decode WAL → build logical rows

Visibility rules: only committed tuples

snapshot-building cho initial sync

slot management

Reorder buffer & commit ordering

Physical replication:

Hot standby dùng MVCC để allow read-only queries

Conflicts với VACUUM

MVCC phải phối hợp với recovery snapshot

17. Conflicts và recovery conflicts (Hot Standby)

Standby có thể bị kill transactions nếu:

VACUUM conflict

Snapshot conflict

Buffer pin conflict

Lock conflict

Catalog conflict

MVCC trên standby hoạt động khác với trên primary!

18. Autovacuum Internals (MVCC-related)

trigger thresholds

worker scheduling

anti-wraparound vacuum

freeze strategy

vac_work_mem ảnh hưởng page pruning

skipping rules qua VM bit

19. Performance pathologies liên quan MVCC

Các lỗi khó chịu thường gặp:

Long-running transactions → bloat cực nặng

Idle in transaction → giữ snapshot → freeze/VM không hoạt động

MultiXactID wraparound

dead tuples trong index → index bloat

hint bits không được set kịp → CLOG read storm

frozen map không cập nhật → vacuum chậm


1️⃣ XID Wraparound & Freeze
Mục tiêu

XID là 32-bit → sau ~4 tỷ transaction sẽ wrap → có nguy cơ mất khả năng xác định visibility tuple.

Cần freeze để đảm bảo MVCC không bị phá vỡ.

Cấu trúc dữ liệu

Tuple header: xmin, xmax

pg_class: relfrozenxid (tuples trong table đã freeze tới XID nào)

CLOG: commit/abort status của XID

Source code liên quan

src/backend/utils/time/tqual.c (TransactionIdIsCurrentTransactionId, HeapTupleSatisfiesXmin)

src/backend/access/heap/pruneheap.c (heap_freeze_tuple)

Tác động

Nếu không freeze → wraparound → database corruption

Autovacuum: chống wraparound, ưu tiên các table lâu không vacuum

Tối ưu

Giám sát age(relfrozenxid)

Autovacuum vacuum_freeze_min_age, vacuum_freeze_table_age

Tránh long-running transactions giữ snapshot cũ

2️⃣ Visibility Map
Mục tiêu

Giúp index-only scans skip heap reads

Giúp VACUUM skip pages all-visible

Cấu trúc

2 bits/page: all-visible, all-frozen

Thông tin được lưu trong files: pg_visibility

Source code

src/backend/access/heap/visibilitymap.c

visibilitymap_set, visibilitymap_test, visibilitymap_pin

Tác động

Query đọc nhiều → giảm I/O

VACUUM nhanh hơn nếu nhiều page all-visible

3️⃣ Freeze Map
Mục tiêu

Giúp VACUUM và Freeze tuples mà không phải đọc heap pages

Giảm I/O trong các bảng lớn

Cấu trúc

Bit per page

File: pg_fsm (Free Space Map) + FreezeMap per table

Tác động

Table lớn → tránh full table scan cho freeze

4️⃣ HOT Update (Heap-Only Tuple)
Mục tiêu

Giảm index bloat khi update cột không index

Cấu trúc

HOT chain trên cùng heap page

t_infomask chứa HEAP_HOT_UPDATED

Index trỏ head tuple

Source code

src/backend/access/heap/heapam.c → heap_insert, heap_update

heap_prune_chain

Tác động

Update nhỏ → giảm I/O, giảm dead tuples

Không thể dùng nếu cột index thay đổi

5️⃣ MultiXact Internals
Mục tiêu

Hỗ trợ share locks, key share locks trên row

Cấu trúc

pg_multixact lưu các XID tham gia multi-transaction

Tuple header xmax có thể là MultiXact ID

Source code

src/backend/access/transam/multixact.c

MultiXactIdGetMembers

Tác động

Deadlocks, bloat

VACUUM dọn MultiXact

6️⃣ Serializable Snapshot Isolation (SSI)
Mục tiêu

Đạt serializability mà vẫn dùng MVCC

Tránh 2PL blocking

Cấu trúc

Detect dangerous structures: rw-conflict edges

Predicate locks + SSI manager

Source code

src/backend/access/transam/serializable.c

SSIResolveConflicts, SSIGetPredicateLock

Tác động

Transaction abort khi conflict

Snapshot isolation + serializability

7️⃣ SLRU subsystem (pg_xact, pg_subtrans, pg_multixact)
Mục tiêu

Lưu commit/abort state của XID, subtransaction, multixact

Cấu trúc

Simple LRU (SLRU) pages

pg_xact → XID commit/abort

pg_subtrans → subtransactions parent

Source code

src/backend/access/transam/slru.c

SlruReadPage, SlruWritePage

Tác động

Visibility check nhanh, hint bits giảm truy cập SLRU

Write-heavy → contention trên SLRU

8️⃣ Index Visibility Rules
Mục tiêu

Index entry luôn trỏ head tuple

Dead tuples không được index-only scan nếu VM không set all-visible

Source code

src/backend/access/heap/heapam.c → visibility rules

index_getnext_tid + index_fetch_heap logic

Tác động

Index-only scan phụ thuộc VM & hint bits

HOT update giảm index bloat

9️⃣ Snapshot Internals
Mục tiêu

Xác định tuple visible với transaction hiện tại

Cấu trúc

xmin, xmax

xip array (active XID list)

subxip array

snapshot builder: CopyCurrentTransactionSnapshot

Source code

src/backend/utils/time/snapmgr.c

GetTransactionSnapshot, CopyCurrentTransactionSnapshot

Tác động

Read consistency

Long-running snapshots → giữ dead tuples → bloat

🔟 Replication + MVCC
Mục tiêu

Hot standby, logical replication

Cấu trúc

Logical decoding: WAL → committed tuples

Standby: MVCC snapshot để read-only

Replay WAL → set visibility

Source code

src/backend/replication/logical/

ApplyChange, ReorderBufferApplyChange

Hot standby snapshot: GetOldestSafeDecodingXid

Tác động

Standby query có thể bị conflicts

Snapshot age → quyết định dead tuple visibility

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
