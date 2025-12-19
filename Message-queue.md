PostgreSQL có nhiều cơ chế built-in để xử lý message queue và async writing rất hiệu quả.

# **Các loại message queue**

<img width="605" height="183" alt="image" src="https://github.com/user-attachments/assets/fa25b744-4008-4d7b-a93e-4fdddb29c086" />

## **Table - một message queue**

Đây là cách đơn giản và phổ biến nhất.

<img width="720" height="464" alt="image" src="https://github.com/user-attachments/assets/34f9a5b7-a6e3-4d39-8169-16a0f32afd63" />

     CREATE TABLE job_queue (
       id SERIAL PRIMARY KEY,
       job_data JSONB NOT NULL,
       priority INT DEFAULT 100,
       created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
       locked_at TIMESTAMP WITH TIME ZONE,
       processed_at TIMESTAMP WITH TIME ZONE,
       status VARCHAR(50) DEFAULT 'pending'
     );

     -- Index for faster queue operations
     CREATE INDEX job_queue_status_priority_idx ON job_queue (status, priority, created_at)
     WHERE status = 'pending';

     INSERT INTO job_queue (job_data, priority) 
     VALUES ('{"task": "send_email", "recipient": "user@example.com"}', 50);

Dequeueing with SKIP LOCKED

     BEGIN;

     WITH next_job AS (
       SELECT id 
       FROM job_queue
       WHERE status = 'pending'
       ORDER BY priority, created_at
       FOR UPDATE SKIP LOCKED
       LIMIT 1
     )
     UPDATE job_queue
     SET status = 'processing', locked_at = NOW()
     WHERE id = (SELECT id FROM next_job)
     RETURNING id, job_data;

     -- Process the job here

     -- Mark as completed
     UPDATE job_queue 
     SET status = 'completed', processed_at = NOW() 
     WHERE id = [job_id];

     COMMIT;

**Handling Retries**

For robust job processing, implement a retry mechanism:

     -- For failed jobs
     UPDATE job_queue 
     SET status = 'pending', 
         retry_count = retry_count + 1,
         locked_at = NULL
     WHERE id = [job_id] AND retry_count < max_retries;

     -- Or mark as failed if max retries reached
     UPDATE job_queue 
     SET status = 'failed', 
         failed_at = NOW()
     WHERE id = [job_id] AND retry_count >= max_retries;

## **Message Queue khác**

### **PG_NOTIFY (LISTEN / NOTIFY)**

Một tiến trình gửi lệnh NOTIFY channel_name, 'payload'. 
- Các tiến trình khác đang LISTEN channel_name sẽ nhận được dữ liệu ngay lập tức.
- Nếu một Worker bị sập hoặc không kết nối lúc thông báo được gửi, thông báo đó sẽ mất vĩnh viễn. 
- Nó chỉ phù hợp để thông báo có dữ liệu mới để Worker vào kiểm tra bảng.

Thông thường, bạn muốn mỗi khi có một dòng dữ liệu được INSERT vào bảng, 
- Postgres sẽ tự động phát thông báo mà không cần code ứng dụng phải gọi lệnh NOTIFY thủ công

Bước 1: Tạo hàm (Function) xử lý thông báo

     CREATE OR REPLACE FUNCTION notify_new_order()
     RETURNS trigger AS $$
     BEGIN
       -- TG_TABLE_NAME là tên bảng, NEW chứa dữ liệu dòng vừa insert
       -- Chúng ta chuyển dữ liệu dòng đó thành JSON để gửi đi
       PERFORM pg_notify('order_channel', row_to_json(NEW)::text);
       RETURN NEW;
     END;
     $$ LANGUAGE plpgsql;

Bước 2: Gắn Trigger vào bảng Giả sử bạn có bảng orders:

     CREATE TRIGGER trigger_orders_async
     AFTER INSERT ON orders
     FOR EACH ROW
     EXECUTE FUNCTION notify_new_order();


### **Unlogged Tables**

Khi tạo bảng, bạn dùng lệnh CREATE UNLOGGED TABLE queue_table (...).
- Dữ liệu trong bảng này không được ghi vào WAL (Write Ahead Log).
- Tốc độ ghi (Insert/Delete) nhanh hơn rất nhiều vì bỏ qua bước ghi log đĩa cứng.
- Nó rất phù hợp cho hàng đợi mang tính chất tạm thời, ưu tiên tốc độ hơn sự an toàn tuyệt đối.

### **PG_PARTMAN**

Thách thức lớn nhất khi dùng bảng làm Queue là việc DELETE các tin nhắn đã xử lý gây ra hiện tượng "Table Bloat" 

Cách hoạt động: 
- Thay vì dùng 1 bảng duy nhất, bạn phân vùng (Partition) bảng queue theo thời gian (ví dụ: mỗi giờ một bảng).

Ưu điểm: 
- Khi tin nhắn trong một giờ đã xử lý xong, bạn chỉ cần DROP cả phân vùng đó. 
- Thao tác DROP nhanh hơn hàng triệu lần so với DELETE từng dòng và giúp Postgres dọn dẹp bộ nhớ ngay lập tức.

### **Sử dụng PGQ (từ SkyTools)**

Đây là một framework hàng đợi chuyên dụng được phát triển bởi đội ngũ Skype để xử lý tải cực lớn trên PostgreSQL.
- PGQ chia việc xử lý thành các "batch" (lô). 
- Thay vì lấy từng tin nhắn một, Worker lấy một nhóm tin nhắn.
- nó yêu cầu cài đặt thêm extension và quản lý phức tạp hơn.

## **Kịch bản Hybrid Async Architecture**

**Tầng Front-end (Dùng Message Queue ngoài - Redis/RabbitMQ)**

Khi khách hàng nhấn nút "Đặt hàng":
- Hành động: App ghi thông tin đơn hàng vào Redis (hoặc RabbitMQ) và trả về "Thành công" ngay cho khách hàng.
- Lý do: Tốc độ phản hồi cực nhanh (< 10ms), khách hàng không phải chờ DB xử lý.

**Tầng Database (Dùng Table + SKIP LOCKED)**

Worker lấy dữ liệu từ Redis và đổ vào PostgreSQL.
- Hành động: Dữ liệu được lưu vào bảng orders và bảng job_queue.
- Lý do: Đây là nơi lưu trữ bền vững. Nếu hệ thống sập, dữ liệu đơn hàng vẫn nằm trong Postgres.

**Tầng Notification (Dùng LISTEN / NOTIFY)**

Ngay khi đơn hàng được ghi vào bảng orders:
- Hành động: Một Trigger phát lệnh NOTIFY.
- Người nghe: Các Microservices như: Gửi Email xác nhận, Cập nhật bảng Dashboard admin, Đẩy thông báo App.
- Lý do: Các dịch vụ này không cần can thiệp vào Transaction chính, chúng chỉ cần biết "có dữ liệu mới" để làm việc.

<img width="689" height="294" alt="image" src="https://github.com/user-attachments/assets/f91ae557-4deb-44c5-a7fc-6a952b0e7936" />



# **Synchronous Write**

# **Asynchronous Writer**

**kiến trúc Async Writer thường gồm 3 lớp chính:**

Producer (Người tạo): 
- Là ứng dụng web/mobile của bạn. 
- Thay vì gọi lệnh INSERT vào Postgres, nó gửi một "tin nhắn" (JSON/Object) chứa dữ liệu vào Queue.

Message Queue (Hàng đợi): 
- Nơi lưu trữ tạm thời các yêu cầu ghi. 
- Nó đóng vai trò như một cái "đập thủy điện", điều tiết lưu lượng dữ liệu.

Consumer/Worker (Người thực hiện): 
- Một tiến trình chạy ngầm riêng biệt. 
- Nó lấy dữ liệu từ Queue và thực hiện việc ghi thực sự vào PostgreSQL.

**Những kịch bản cần Async Writer**

Hệ thống Log/Tracking: 
- Ghi lại hành vi người dùng (click, xem trang). 
- Dữ liệu này rất lớn nhưng không cần xuất hiện ngay lập tức trong DB.

Gửi thông báo (Notifications): 
- Khi một người đăng bài, hệ thống cần ghi hàng ngàn thông báo cho người theo dõi.

Thanh toán: 
- Sau khi trừ tiền thành công (Sync), việc lưu lịch sử chi tiết hoặc xuất hóa đơn có thể làm bất đồng bộ (Async).

