<img width="1217" height="755" alt="image" src="https://github.com/user-attachments/assets/66e91c8f-1693-4c7f-8f9e-41980989f48d" />

<img width="749" height="411" alt="image" src="https://github.com/user-attachments/assets/c24a168c-4159-4ae0-bfa0-98f7e80600e9" />

# **Background process**

**Postmaster**
- Nó khởi tạo vùng nhớ dùng chung (Shared Memory) 
- lắng nghe các kết nối đến
- khởi động và giám sát tất cả các tiến trình background khác

**Background Writer (bgwriter):**
- Ghi các khối dữ liệu "bẩn" (dirty blocks) từ Shared Buffers ra đĩa

**Checkpointer:**

**WAL Writer:**
- Định kỳ (theo wal_writer_delay) ghi các bản ghi WAL từ wal_buffers ra đĩa.

**Logger (Process Collector):**
- Thu thập thông tin log từ tất cả các tiến trình khác (backend, background ) và ghi chúng ra tệp log của máy chủ.

**Autovacuum Launcher:**
- khởi động và giám sát Autovacuum Worker và Autoanalyze Worker.

**Autovacuum Worker:**
- Thực hiện thao tác VACUUM trên các bảng. 
- VACUUM có trách nhiệm dọn dẹp các phiên bản hàng (row versions) cũ, đã chết (dead tuples) được tạo ra bởi các lệnh UPDATE hoặc DELETE.
- Nó cũng ngăn chặn hiện tượng Transaction ID Wraparound.

**Autoanalyze Worker:**
- Thực hiện thao tác ANALYZE trên các bảng. 
- ANALYZE thu thập thống kê về sự phân bố dữ liệu trong bảng, giúp trình tối ưu hóa truy vấn (Query Planner) chọn ra kế hoạch thực thi truy vấn hiệu quả nhất.

# **VACUUM lazy freeze**