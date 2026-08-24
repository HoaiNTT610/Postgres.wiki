<pre>
Scalability (khả năng mở rộng) trong PostgreSQL:
là bài toán tối ưu hóa hệ thống để xử lý lượng dữ liệu lớn hơn 
và lượng truy cập (concurrency) cao hơn

Có hai hình thức mở rộng chính:
1. Scale-up (Vertical Scalability): 
- Là việc tăng cường sức mạnh cho một máy chủ duy nhất (thêm CPU, RAM, hoặc nâng cấp ổ cứng SSD).
2. Scale-out (Horizontal Scalability): 
- Là việc thêm nhiều máy chủ mới vào hệ thống để chia sẻ tải.

Kiến trúc High Availability (HA) & Failover:
Khả năng mở rộng luôn đi kèm với tính sẵn sàng cao để hệ thống không bị gián đoạn
</pre>

<pre>
Top Strategies for Achieving PostgreSQL Database Scalability:

1. Replication - Đọc quy mô lớn
Chia tải các câu lệnh đọc (SELECT) sang các máy chủ phụ (Replicas) 
để giảm tải cho máy chủ chính (Primary/Master).

2. Sharding- Ghi quy mô lớn
- Sharding chia dữ liệu ra nhiều server vật lý khác nhau.
- Cơ chế: Một bộ điều phối (Coordinator) sẽ quyết định dữ liệu nằm ở node nào.
- Citus là công cụ phổ biến nhất để biến Postgres thành một cơ sở dữ liệu phân tán.
- Thử thách: Việc Join dữ liệu giữa các shard rất phức tạp và tốn tài nguyên mạng.

3. Data Distribution (Phân phối dữ liệu)
- cân bằng tải (load balancing)

4. Tối ưu hóa bên trong (In-Database Scalability)

4.1. Partitioning (Phân vùng dữ liệu - Scale trên 1 Server)
Chia một bảng lớn thành các bảng con nhỏ hơn (Child tables)
dựa trên một tiêu chí (thời gian, ID, vùng miền)
- Ví dụ: Chia bảng orders theo từng tháng.

4.2. Indexing: 
Sử dụng đúng loại Index (B-Tree, GIN cho dữ liệu JSONB, BRIN cho dữ liệu lớn theo thời gian).
- Explain Analyze:
Công cụ bắt buộc để xem Postgres "nghĩ" gì khi chạy truy vấn và nó bị nghẽn ở đâu.

4.3. Vacuuming:
PostgreSQL cần cơ chế dọn dẹp dữ liệu rác (Auto-vacuum)
để tránh tình trạng "phình" dữ liệu (Bloat) làm chậm hệ thống.
</pre>

# **Horizontal Scaling: Distributing the Load**

## **Read Replicas: Offloading Select Queries**
<pre>
Let’s say 80% of your database workload is read operations (SELECT queries). 
- You can create read replicas – copies of your database
that stay in sync with the primary but only serve read operations.
</pre>

<img width="844" height="795" alt="image" src="https://github.com/user-attachments/assets/cd4fd6f4-3f3f-4624-be45-b43882e13e5f" />

## **Sharding: Dividing Your Data**
<pre>
Sharding divides your data across multiple independent database servers based on some logical division.

Imagine our library has grown so large we split our collection:
- Branch 1: Books with titles A-M
- Branch 2: Books with titles N-Z

Similarly, you might shard your user database by user_id ranges:
- Shard 1: user_id 1-1,000,000
- Shard 2: user_id 1,000,001-2,000,000
</pre>
### **Hot Shard**
<pre>
Vấn đề Hot Shard chủ yếu xuất phát từ việc chọn Khóa Phân mảnh (Shard Key) không phù hợp
dẫn đến phân tán dữ liệu và tải trọng không đồng đều (uneven distribution):

Dữ liệu Bị Lệch (Data Skew):
- Xảy ra khi một dải giá trị Shard Key cụ thể (ví dụ: một country_code hoặc tenant_id đặc biệt)
tương ứng với lượng lớn dữ liệu so với các giá trị khác.
- Ví dụ: Nếu bạn Shard theo country_code và Shard A chứa US, 
Shard A sẽ có số lượng bản ghi lớn gấp nhiều lần Shard chứa VN hoặc LA,
dẫn đến việc quản lý dữ liệu trên Shard A trở nên chậm chạp.

Tải trọng Bị Lệch (Load Skew/Traffic Skew):
- Xảy ra khi một Shard, dù có thể không chứa nhiều dữ liệu hơn,
nhưng lại nhận được phần lớn truy vấn Đọc và Ghi.
- Ví dụ: Trong một mạng xã hội, dữ liệu của một người dùng nổi tiếng có thể nằm trên một Shard.
Mọi tương tác, bình luận, và lượt xem nhắm vào người này sẽ đổ dồn về Shard đó, khiến nó bị quá tải.

Hot Shard không chỉ làm chậm chính nó mà còn ảnh hưởng đến toàn bộ kiến trúc:
- Giảm Hiệu suất Toàn cục: 
Tốc độ phản hồi của bất kỳ truy vấn nào phải qua Hot Shard sẽ chậm, 
làm giảm Thông lượng (Throughput) chung của hệ thống.
- Tiêu hao Tài nguyên: 
Shard nóng tiêu thụ CPU, RAM và IOPS (I/O Operations Per Second) đến mức giới hạn,
trong khi các Shards khác lại hoạt động ở mức dưới tải. Đây là sự lãng phí tài nguyên.
</pre>

# **Sharding & Partitioning**
<pre>
Dùng Partitioning khi: 
- Bảng của bạn bắt đầu đạt ngưỡng vài chục triệu dòng, 
các truy vấn bắt đầu chậm lại, 
hoặc bạn cần xóa dữ liệu cũ định kỳ.

Dùng Sharding khi: 
- Một Server đơn lẻ không còn chịu nổi tải (hết dung lượng hoặc CPU luôn ở mức 100%) 
dù bạn đã nâng cấp cấu hình phần cứng (Vertical Scaling) lên mức tối đa.
</pre>
## **Partition Pruning**
<pre>
Partition pruning: quá trình loại bỏ những partition không thể chứa dữ liệu thỏa điều kiện WHERE,
giúp:
- Giảm số table/index phải scan
- Tăng tốc query đáng kể

Hai loại partition pruning
- Plan-time pruning (lúc lập plan)
- Execution-time pruning (lúc chạy)

Plan-time pruning (lúc lập plan)
- Xảy ra khi điều kiện WHERE là hằng số
- Diễn ra trước khi query chạy
- Rất hiệu quả
- Ví dụ: WHERE order_date >= '2024-01-01'
- Planner biết ngay partition nào hợp lệ.

Execution-time pruning (lúc chạy)
- Khi điều kiện phụ thuộc vào parameter
- Ví dụ prepared statement, function argument
    PREPARE q(date) AS
    SELECT * FROM orders WHERE order_date = $1;
    ➡ PostgreSQL chưa biết giá trị $1 khi lập plan, nên:

- Lập plan chung
- Đến lúc execute mới prune partition
</pre>

<pre>
**Join với partition table**

Optimizer có thể:
- Prune partition trước khi join
- Hoặc prune sau khi join (phức tạp hơn)

PostgreSQL 12+ hỗ trợ:
- Partition-wise join
- Join từng cặp partition tương ứng → giảm dữ liệu trung gian
</pre>
