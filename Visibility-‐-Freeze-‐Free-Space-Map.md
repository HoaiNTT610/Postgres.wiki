# **Visibility Map (VM)**
<pre>
Visibility Map (VM) lưu 2 bit cho mỗi page: all-visible và all-frozen. 

1. All-Frozen Bit
- Bit này trong visibility map đánh dấu page mà tất cả các tuple đã được freeze.
- Freeze là quá trình convert các XID cũ sang FrozenXID để tránh transaction ID wraparound.
Lợi ích:
- Autovacuum có thể skip page này.
- Giảm overhead khi scan table.

2. All-Visible Bit
- Bit này trong visibility map đánh dấu page mà tất cả tuple đều visible với tất cả transaction hiện tại.

Lợi ích:
- Sequential scan có thể bỏ qua kiểm tra visibility của tuple → tăng tốc scan.
</pre>

<pre>
VACUUM và ANALYZE sử dụng VM:

1. VACUUM:
- Nếu all-visible = 1 → page không có tuple chết → skip.
- Nếu all-frozen = 1 → page không cần freeze nữa → skip.

2. ANALYZE:
- Có thể dùng VM để chỉ scan page có dữ liệu mới → tiết kiệm thời gian.
- VM giúp tăng hiệu năng đáng kể cho maintenance operations.
</pre>

<pre>
Hint bits + VM

1. Hint bits: nằm trong heap page, 
đánh dấu tuple đã visible cho tất cả các transaction cũ
→ giảm kiểm tra visibility.

Kết hợp VM + hint bits:
- VM = tất cả các page đều visible → index-only scan skip heap.
- Hint bits giúp xác nhận từng tuple visible nhanh mà không phải WAL.
</pre>

<pre>
VACUUM, FREEZE, và XID wraparound — cơ chế bảo trì thiết yếu

Vì mỗi UPDATE/DELETE sinh phiên bản cũ (dead tuple), PostgreSQL dùng VACUUM để: 
- (1) giải phóng không gian, 
- (2) cập nhật visibility map, 
- (3) freeze các XID cũ để tránh wraparound. 

Vacuum có cơ chế autovacuum chạy tự động theo threshold. 

Freeze: 
- khi một tuple có xmin rất cũ (đến ngưỡng), 
VACUUM sẽ set xmin thành FrozenXID (đại diện là “always-visible”) 
để không còn phụ thuộc vào XID cũ nữa. 
- Nếu không làm kịp, XID sẽ “wrap around” (vòng) và gây mất dữ liệu/consistency. 
- Bạn có thể kiểm tra age(relfrozenxid) trong pg_class để xem mức độ gần wraparound
</pre>
# **Freeze Map (FM)**
<pre>
- Page nào đã “frozen” hoàn toàn thì được đánh dấu
- giúp VACUUM skip page mà không cần đọc heap
</pre>

<pre>
Tại sao đã có FM nhưng vẫn có All-Frozen bit trong VM như nào:

All-Frozen bit trong VM tồn tại để VACUUM check nhanh mà không cần truy FM hoặc heap.
Cụ thể:
VACUUM đọc VM → xem All-Frozen bit.
- Nếu 1 → toàn bộ page đã frozen → skip page.
- Nếu 0 → cần đọc heap page để freeze các tuple → có thể cập nhật FM sau khi freeze xong.
Như vậy, VM All-Frozen bit giúp VACUUM giảm I/O, 
còn FM là cơ chế chính để quản lý trạng thái freeze lâu dài.

Về mặt ý nghĩa: nếu page có trong FM thì All-Frozen bit trong VM cũng bằng 1
- Tuy nhiên: FM và VM All-Frozen bit không luôn đồng bộ 100% 
- Bởi vì : Cập nhật VM và FM diễn ra độc lập
</pre>

# **Free Space Map – FSM**