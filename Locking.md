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

