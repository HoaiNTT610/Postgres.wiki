**Corruption (Lỗi hỏng dữ liệu):**

Nhận diện các dấu hiệu của lỗi hỏng dữ liệu (ví dụ: lỗi Checksum) và các bước cơ bản để phục hồi từ Backup/Replication hoặc sử dụng các công cụ cứu hộ.

**Phân tích Crash Log:**

Kỹ năng đọc và phân tích các tệp log khi PostgreSQL gặp sự cố (Crash) để xác định nguyên nhân gốc rễ (ví dụ: lỗi bộ nhớ, lỗi phân đoạn).

**Tóm tắt quy trình xử lý khi Database chậm:**

Check pg_stat_activity: Có ai đang khóa ai không? Có quá nhiều kết nối không?

Check pg_stat_statements: Câu query nào đang ngốn nhiều thời gian nhất?

Dùng EXPLAIN ANALYZE: Tại sao câu query đó lại chậm? Có thiếu Index không?

Check OS: RAM có bị hết không? Ổ cứng có đang bị quá tải không?