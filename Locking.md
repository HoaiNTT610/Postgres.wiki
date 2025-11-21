Object Level Locks

Row Level Locks

# **MVCC (Multi-Version Concurrency Control)**

MVCC là một phương pháp điều khiển đồng thời (concurrency control) đa-phiên bản: 
- hệ thống giữ nhiều phiên bản của mỗi hàng (row) dữ liệu để các giao dịch (transactions) có thể đọc và/hoặc viết mà tránh bị chặn nhau. 
- Ưu điểm chính: reads không chặn writes và writes không chặn reads (trong rất nhiều trường hợp)

**Cách hoạt động trong PostgreSQL**

**Transaction IDs (XID) và thông tin phiên bản**
- Mỗi giao dịch trong PostgreSQL được gán một Transaction ID (XID). 
- Mỗi hàng (tuple) có các trường metadata như xmin (Transaction ID (XID) tạo ra hàng đó) và xmax (Transaction ID “xoá” hoặc biến đổi hàng đó)

Khi cập nhật (UPDATE):
- PostgreSQL không ghi đè trực tiếp phiên bản cũ mà tạo một phiên bản mới (tuple mới) 
- đánh dấu phiên bản cũ thành “dead” (chết) 
- phiên bản cũ còn tồn tại cho tới khi dọn dẹp (VACUUM) thực hiện. 

**Snapshot và hiển thị dữ liệu**

Giao dịch bắt đầu sẽ nhìn vào một “snapshot” (ảnh chụp) của dữ liệu tại thời điểm đó và chỉ thấy các phiên bản hàng mà hợp lệ với snapshot đó. 
- Khi một hàng được cập nhật vừa khi có giao dịch khác đang đọc, giao dịch đọc sẽ tiếp tục đọc phiên bản cũ, còn giao dịch cập nhật sẽ tạo bản mới. 
- Vì thế đọc không bị chặn cập nhật và ngược lại. 

**Những vấn đề liên quan và xử lý**
- Vì mỗi cập nhật tạo phiên bản mới, nếu không dọn dẹp đúng cách có thể sinh ra nhiều “dead tuples” (hàng chết) khiến bảng/chỉ mục phình to và hiệu năng bị ảnh hưởng. 
- PostgreSQL dùng cơ chế VACUUM (và VACUUM FREEZE) để làm sạch những phiên bản không còn cần thiết và tránh rủi ro “transaction ID wraparound” (XID quay vòng) ảnh hưởng tới tính nhất quán. 

**Mức độ cô lập giao dịch (isolation levels)**
- PostgreSQL hỗ trợ các mức độ isolation: Read Committed, Repeatable Read, Serializable. Trong model MVCC, snapshot isolation là cơ bản. 
- Ở mức cao nhất (Serializable Snapshot Isolation - SSI), PostgreSQL đảm bảo tính serializability mà vẫn tận dụng MVCC. 
PostgreSQL

**Những kiến thức liên quan**

Dead tuple & bloat: 
- Khi hàng bị cập nhật nhiều lần, các phiên bản cũ trở thành dead tuples; 
- nếu VACUUM không chạy hoặc bảng lớn, sẽ có “bloat” (phình bảng) và chỉ mục lớn chậm.

Hot updates / HOT chains: 
- Để giảm overhead khi cập nhật, PostgreSQL có khái niệm HOT updates (Heap-Only Tuple) nếu cột chỉ mục không thay đổi — giúp tránh phải cập nhật chỉ mục.

XID wraparound: 
- XID có giới hạn; nếu không freeze đúng lúc thì có nguy cơ wraparound, toàn bộ bảng có thể bị đánh dấu cần VACUUM FREEZE.

Phụ chỉ mục và version chaining: Khi phiên bản mới được tạo, chỉ mục có thể vẫn trỏ tới phiên bản cũ hoặc tới chuỗi các phiên bản, nên truy vấn có thể phải tìm đúng phiên bản hợp lệ theo snapshot.

**Cấu trúc tuple trong heap (Heap tuple) — những trường ẩn quan trọng**

Mỗi bản ghi vật lý (tuple) trong heap có header chứa metadata hệ thống: 
- xmin (XID của transaction tạo tuple), 
- xmax (XID của transaction xóa/khóa/supersede tuple), 
- cùng các infomask/hint bits (ví dụ: đã được đánh dấu committed/aborted/hashint) và các cờ khác. 
- Visibility của một tuple so với một snapshot được quyết định bằng xmin/xmax kết hợp với thông tin commit trong CLOG/pg_xact và các hint bits. 

Hint bits: 
- để tránh phải truy vấn CLOG quá thường xuyên, 
- khi backend đọc thấy một XID đã commit/aborted nó có thể viết “hint bit” vào header để cho lần sau không cần tra CLOG nữa.
- Nhưng hint bit là tối ưu hóa không thay đổi semantic.

**Quy tắc visibility**

**Snapshot / Isolation levels** — điểm sinh snapshot ảnh hưởng ra sao

Read Committed: 
- mỗi statement lấy snapshot mới (statement-level snapshot).

Repeatable Read / Serializable: 
- transaction lấy snapshot tại thời điểm bắt đầu và dùng cho toàn bộ transaction. 
- PostgreSQL hiện triển khai Serializable bằng Serializable Snapshot Isolation (SSI) — model snapshot + detection of dangerous structures

Hậu quả thực tế: 
- transaction dài giữ một snapshot “cũ” có thể ngăn VACUUM dọn các tuples cũ (dead tuples) vì chúng có thể vẫn cần cho snapshot đó.

**HOT updates (Heap-Only Tuples)** — giảm chi phí cập nhật chỉ mục

Khi UPDATE không thay đổi bất kỳ cột nào được tham chiếu bởi index, PostgreSQL có thể tạo một HOT tuple: 
- một tuple mới trên cùng page
- và không cần cập nhật chỉ mục (index vẫn trỏ tới heap item pointer cũ — chain tới phiên bản mới). 
- Điều này giảm I/O và tránh làm to chỉ mục. 
- Tuy nhiên HOT chỉ xảy ra nếu có đủ chỗ trống trên page. 

Thiết kế thực tế: tránh index những cột thường xuyên update nếu muốn tận dụng HOT.

**Visibility Map & Index-only scans**

Visibility Map (VM) lưu 2 bit cho mỗi page: all-visible và all-frozen. 

Nếu page được đánh dấu all-visible:
- thì index-only scan có thể trả kết quả mà không cần truy heap để kiểm tra visibility => tăng tốc index-only scans. 
- VM được cập nhật bởi VACUUM và các truy vấn khi phù hợp

**VACUUM, FREEZE, và XID wraparound **— cơ chế bảo trì thiết yếu

Vì mỗi UPDATE/DELETE sinh phiên bản cũ (dead tuple), PostgreSQL dùng VACUUM để: 
- (1) giải phóng không gian, 
- (2) cập nhật visibility map, 
- (3) freeze các XID cũ để tránh wraparound. 

Vacuum có cơ chế autovacuum chạy tự động theo threshold. 

Freeze: 
- khi một tuple có xmin rất cũ (đến ngưỡng), VACUUM sẽ set xmin thành FrozenXID (đại diện là “always-visible”) để không còn phụ thuộc vào XID cũ nữa. 
- Nếu không làm kịp, XID sẽ “wrap around” (vòng) và gây mất dữ liệu/consistency. 
- Bạn có thể kiểm tra age(relfrozenxid) trong pg_class để xem mức độ gần wraparound

**MultiXact (Multi-transaction IDs)** — khi nhiều tx lock cùng row
- Khi nhiều transaction cùng giữ lock trên cùng một row (ví dụ share locks), PostgreSQL tạo một MultiXact ID; 
- thay vì ghi một XID đơn vào xmax, nó ghi MultiXact ID. 
- Cấu trúc MultiXact lưu danh sách tất cả XID kèm loại lock. 
- Cần chú ý: multi-xact có thể gây bloat riêng (multixact member files) và cũng cần VACUUM để dọn dẹp

**Serializable Snapshot Isolation (SSI)** — cách PostgreSQL đạt serializability mà vẫn dùng MVCC

PostgreSQL dùng SSI: 
- chạy snapshot isolation nhưng giám sát các rw-conflict edges để phát hiện “dangerous structures” (các mẫu gây bất đồng bộ khi serialize) 
- và chủ động abort một transaction để bảo đảm tính serializable. 
- Cơ chế này dùng predicate locks/SSI manager để detec

## **HOÀN CHỈNH KIẾN THỨC MVCC TRONG POSTGRESQL**

1. Transaction ID Wraparound & Freeze Mechanics

🔥 Chủ đề cực quan trọng, liên quan trực tiếp MVCC.

XID là 32-bit → sẽ overflow (wraparound) sau ~4 tỷ transactions

Mỗi tuple có xmin/xmax là 32-bit → cần “freeze” để an toàn

Freeze map, visibility map, all-frozen/all-visible bits

VACUUM FREEZE thuật toán

Anti-wraparound VACUUM (autovacuum với bậc ưu tiên cao)

=> Đây là phần nhiều hệ thống không biết nhưng lại gây database corruption nếu bỏ qua.

2. Visibility Map (VM)

MVCC optimization cực mạnh, liên quan đến index-only scans.

Mỗi page có 2 bits: all-visible, all-frozen

Index-only scan dùng VM để skip đọc heap

VACUUM và ANALYZE dựa vào VM

Hint bits + VM = giảm truy cập heap rất lớn

Các race conditions quanh bit setting không WAL-logged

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