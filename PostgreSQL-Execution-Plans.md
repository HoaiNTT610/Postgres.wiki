<img width="1279" height="720" alt="image" src="https://github.com/user-attachments/assets/211ea0f9-b681-43f1-80cc-41c488d06ca8" />

Chi tiết các giai đoạn theo sơ đồ:
<pre>
1. SQL Query (Truy vấn đầu vào)
Khi người dùng gửi một câu lệnh SQL (ví dụ: SELECT * FROM table... WHERE...).
Tại đây, hệ thống thực hiện:
- Parsing (Phân tích cú pháp):
+ Kiểm tra xem câu lệnh có đúng ngữ pháp SQL không.
- Rewriting (Ghi lại):
+ Áp dụng các quy tắc (rules) để biến đổi câu lệnh, chẳng hạn như thay thế VIEW bằng truy vấn gốc bên dưới.
2. Logical Plan (Kế hoạch logic)
Sau khi phân tích, truy vấn được chuyển đổi thành một cây cấu trúc dữ liệu biểu diễn các Logical Operations (Các phép toán logic).
Giai đoạn này sử dụng Relational Algebra (Đại số quan hệ) để xác định những gì cần làm
ví dụ: (thực hiện phép Join, phép Filter/chọn lọc) mà chưa quan tâm đến việc thực hiện như thế nào.
3. Plan Space Exploration (Khám phá không gian kế hoạch)
Đây là giai đoạn phức tạp nhất, nơi Optimizer tìm kiếm con đường tối ưu.
- Heuristics & Costs: Bộ tối ưu hóa sử dụng
+ các quy tắc thực nghiệm (heuristics)
+ và các mô hình chi phí (costs)
dựa trên số liệu thống kê của bảng (số hàng, số trang dữ liệu).
- Transformation Rules:
+ Nó thử nghiệm các cách sắp xếp khác nhau
+ ví dụ: thay đổi thứ tự Join giữa các bảng để tìm ra phương án tốn ít tài nguyên nhất.
4. Physical Plan (Kế hoạch vật lý)
Từ các lựa chọn logic, bộ tối ưu hóa chọn ra các thuật toán thực thi cụ thể:
- Access Methods: Quyết định dùng: 
+ Seq Scan (quét tuần tự)
+ hay Index Scan (quét qua chỉ mục).
- Join Algorithms: Quyết định dùng: 
+ Hash Join,
+ Nested Loop Join,
+ hay Merge Join.
5. Query Execution (Thực thi truy vấn)
Bước cuối cùng là đưa kế hoạch vật lý vào thực hiện:
- Analyze & Execute:
+ CPU và Disk I/O phối hợp để lấy dữ liệu.
+ Kết quả sau đó được trả về cho người dùng.
</pre>

<pre>
Các thành phần cốt lõi (Biểu tượng hàng dưới)
- Transformation Rules:
+ Các công thức toán học để biến đổi truy vấn mà không làm thay đổi kết quả.
- Heuristics:
+ Các "mẹo" hoặc quy tắc cứng giúp loại bỏ nhanh các phương án thực thi tồi.
- Costs:
+ Trọng số tính toán dựa trên RAM, CPU và tốc độ ổ đĩa để so sánh các kế hoạch.
- Plan Space:
+ Tập hợp tất cả các cách khả thi để thực hiện một truy vấn (không gian này có thể rất lớn với các truy vấn phức tạp).
</pre>

**Tận dụng EXPLAIN (ANALYZE, BUFFERS) để xem Execution Plans:**
<pre>
ANALYZE:
- Buộc PostgreSQL phải thực sự chạy truy vấn.
- Thay vì chỉ đoán, nó sẽ đếm chính xác có bao nhiêu dòng được trả về.

BUFFERS:
Cho bạn biết dữ liệu đến từ đâu.
- shared hit: Dữ liệu đã có sẵn trong RAM (tốt).
- shared read: Dữ liệu phải đọc từ ổ đĩa (chậm).
- written: Phải ghi xuống đĩa (thường là do bộ nhớ tạm không đủ).
</pre>

Kỹ thuật The Drift

Ví dụ:
<pre>
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders
WHERE tenant_id = 42 AND created_at >= now() - interval '7 days';
</pre>

Giả sử kết quả trả về như sau:
- Planner ước tính (rows): 10 dòng.
- Thực tế chạy (actual rows): 500,000 dòng.

Hệ quả:
- Vì nghĩ chỉ có 10 dòng, Planner có thể đã chọn Index Scan (phù hợp với ít dữ liệu).
- Nhưng với 500,000 dòng, một cú Seq Scan (quét tuần tự) hoặc một loại Index khác sẽ nhanh hơn nhiều.
- Việc chọn sai thuật toán này khiến truy vấn bị "treo" hoặc chạy cực chậm.

