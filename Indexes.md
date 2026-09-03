# Quyết định để đánh index
<pre>
Query có WHERE, JOIN, ORDER BY, GROUP BY
- Nếu không có WHERE, JOIN => cần lấy data của full bảng → index ít tác dụng

Query có trả về nhiều hay ít record?
- Nếu trả nhiều (10%–100% bảng) → index ít tác dụng
- Nếu trả ít (1%–5% bảng) → index rất hiệu quả

Cardinality
- Cột có nhiều giá trị khác nhau (ví dụ: email, user_id). Index cực kỳ hiệu quả.
- Cột có ít giá trị lặp đi lặp lại (ví dụ: gender nam/nữ, status 0/1). Dù bạn có dùng WHERE status = 1, hệ thống thường sẽ quét toàn bộ bảng (Full Table Scan) vì index không giúp lọc được bao nhiêu.

Kích thước bảng

Query chạy thường xuyên hay không

Nullability
- Cột chứa quá nhiều NULL không nên đánh index?? Check lại tùy hệ quản trị CSDL
- Postgres có cơ chế xử lý NULL khá thông minh so với các hệ quản trị CSDL khác
- Partial Index là "vũ khí hạng nặng" của PostgreSQL giúp giải quyết triệt để vấn đề cột nhiều NULL
</pre>

<pre>
CREATE INDEX idx_user_phone_not_null 
ON users (phone_number) 
WHERE phone_number IS NOT NULL;
</pre>


# Tiêu chí để có index tốt
<pre>
Thứ tự cột để đánh index
- Selectivity (quan trọng nhất). Đặt cột có tính phân giải cao trước
- Ví dụ: user_id, uuid, phone, email trước gender, status, boolean
- Kiểu so sánh cột: Equality đặt trước, Range đặt sau. Nhưng phải xem dữ liệu thực tế (selectivity quyết định).
- Tuy nhiên phải kiểm tra tần suất query. Nếu 90% query lọc theo user_id, 10% lọc theo product_id thì (user_id, product_id) hợp lý hơn.

Nếu tạo (A,B,C)
- câu lọc A=… hoặc A,B=… sẽ dùng được
- lọc B=… hoặc C=… thì không dùng được

Index nên cover đồng thời:
- filter
- order
- limit

multi column > nhiều single index
- Tránh tạo: (a), (b) và (a,b)

partial index nếu chỉ lọc một subset
- CREATE INDEX ON orders(created_at) WHERE status = 'success';

INCLUDE columns để dùng index only scan
- CREATE INDEX ON orders(customer_id) INCLUDE(created_at, total);
- Giảm I/O khi query chỉ đọc dữ liệu.

Nếu index dài + write nhiều → dùng BRIN
- Bảng log vài trăm triệu tuple, (created_at, id) bằng B-Tree sẽ rất nặng → BRIN tốt hơn (block range index).

B-tree index depth càng sâu → lookup cost tăng.
- Index quá nhiều rows → depth tăng.
- Solution: partial index, BRIN, archive old data

Tần suất Read vs. Write data
- Nếu một cột được cập nhật liên tục (ví dụ: last_login_at), việc đánh Index trên đó có thể làm chậm toàn bộ hệ thống ghi

Kích thước kiểu dữ liệu (Index Key Size)
- Độ rộng của Index ảnh hưởng trực tiếp đến số lượng trang dữ liệu (pages) phải nạp vào RAM (Buffer Cache).
- Ưu tiên Index trên các kiểu dữ liệu có kích thước cố định và nhỏ (Integer, BigInt) hơn là kiểu chuỗi (Varchar, Text).
- Nếu bắt buộc phải Index một văn bản dài, hãy cân nhắc chỉ lấy một phần đầu của chuỗi (Prefix Index).

Sử dụng Index cho Join (Join Columns)
- Luôn đảm bảo các cột tham gia vào mệnh đề ON của JOIN được đánh Index ở cả hai phía (đặc biệt là phía bảng bị Join) để tránh Nested Loop Join phải quét toàn bộ bảng (Sequential Scan).
</pre>
# **Tình huống Prefetch penalty**
<pre>
Prefetch penalty thường xảy ra ở hai kịch bản:
- Index Scan vs. Table Scan
- Index Range Scan quá rộng
Khi bạn truy vấn một khoảng dữ liệu (ví dụ: WHERE id > 100 AND id < 100000), Database có thể kích hoạt cơ chế đọc trước hàng loạt.

Khi index scan, PostgreSQL phải:
- tìm row theo index
- nhảy vào heap page tương ứng

Nếu dữ liệu table không theo cùng thứ tự với index, thì mỗi lookup sẽ đi đến một page khác nhau.
- nhiều random IO
- mất thời gian
- phải prefetch nhiều blocks = penalty
</pre>

<pre>
Giả sử có index: CREATE INDEX idx_orders_created ON orders(created_at);

Nhưng dữ liệu trong heap không được lưu theo timestamp.
</pre>
<img width="236" height="131" alt="image" src="https://github.com/user-attachments/assets/c4f5e27b-9657-4b6b-adcb-89dbd4ec8f17" />
<pre>
Index thì order theo thời gian đúng, nhưng heap thì lưu lung tung.

→ Khi đọc range: WHERE created_at >= now() - interval '7 days'
- PostgreSQL phải nhảy đến từng row, từng page khác nhau → random IO rất lớn.
</pre>
**Heap file**
<pre>
là vùng dữ liệu “physical” trong table. Dữ liệu được lưu theo thứ tự INSERT, không theo index.

Nếu INSERT không theo created_at tăng dần → heap rời rạc.

Nếu UPDATE nhiều → tuple mới sinh ra ở page khác → heap ngày càng loạn.

→ Index scan phải chuyển page liên tục → random I/O.
</pre>
# **Implicit Casting**
<pre>
Nếu cột phone là varchar nhưng query WHERE phone = 0987654321 (truyền vào kiểu int)
- PostgreSQL sẽ phải convert toàn bộ cột sang số để so sánh.
- Hệ quả: Index bị vô hiệu hóa, dẫn đến Sequential Scan.
</pre>
# **Surgical Indexing với Partial Index**
<pre>
table Tasks có 10 triệu dòng
- trong đó 9.9 triệu dòng đã status = 'completed'
- chỉ quan tâm đến các task đang xử lý (status = 'processing').

CREATE INDEX idx_active_tasks ON tasks (created_at)
WHERE status = 'processing';

Lợi ích:
- Index này cực nhỏ, nằm trọn trong RAM
- giúp tìm kiếm task mới nhanh gấp hàng chục lần so với việc đánh index lên toàn bộ cột status.
</pre>
# **Hiệu ứng "Clustering Factor"**
<pre>
PostgreSQL có một chỉ số gọi là correlation trong pg_stats.
- Nếu dữ liệu trên đĩa được sắp xếp vật lý gần giống với thứ tự của Index (ví dụ: cột id tăng dần hoặc created_at), Index sẽ chạy cực nhanh vì giảm được việc "nhảy" đầu đọc giữa các block khác nhau.
- Nếu một bảng bị query theo thời gian rất nhiều nhưng dữ liệu bị xáo trộn do update/delete, hãy cân nhắc dùng lệnh CLUSTER table_name USING index_name; để sắp xếp lại bảng (lưu ý: lệnh này gây khóa bảng).
</pre>
# **Btree Index**
<pre>
**B-trees have a few important traits:**

B-trees are balanced
- Therefore, search for any value takes the same time.

B-trees are multi-branched, that is, each page (usually 8 KB) contains a lot of (hundreds) TIDs. 
- As a result, the depth of B-trees is pretty small, actually up to 4–5 for very large tables.

Data in the index is sorted in nondecreasing order (both between pages and inside each page), and same-level pages are connected to one another by a bidirectional list. 
- Therefore, we can get an ordered data set just by a list walk one or the other direction without returning to the root each time.
</pre>
<img width="681" height="326" alt="image" src="https://github.com/user-attachments/assets/06fa9bf8-436f-4502-8c3e-89cfee122c15" />

**A 3-level B-tree index**

<img width="905" height="354" alt="image" src="https://github.com/user-attachments/assets/b0b08a5d-6f17-42d3-8695-b38e7a8b6f31" />

## **Using B-tree index to Search data**

### **Search by equality**

indexed-field = expression 

**Ex: search the key of 49.**

<img width="681" height="314" alt="image" src="https://github.com/user-attachments/assets/e8e9d25f-e3aa-421f-bb41-61aeaf0b8334" />

**Ex: search a row with an id of 689**

<img width="919" height="353" alt="image" src="https://github.com/user-attachments/assets/054b0fa4-3878-423d-bdef-34ebb32243ad" />


### **Search by inequality**
<pre>
condition "indexed-field ≤ expression" (or "indexed-field ≥ expression"), 
- first : find a value (if any) in the index by the equality condition "indexed-field = expression" 
- then walk through leaf pages in the appropriate direction to the end.
</pre>
**Ex: search for n ≤ 35:**

<img width="675" height="319" alt="image" src="https://github.com/user-attachments/assets/5c9523c7-bc51-4ab8-b879-590bceff17a8" />

### **Search by range**
<pre>
When searching by range "expression1 ≤ indexed-field ≤ expression2":
- find a value by condition "indexed-field = expression1"
- and then keep walking through leaf pages while the condition "indexed-field ≤ expression2" is met; 
- or vice versa: start with the second expression and walk in an opposite direction until we reach the first expression.
</pre>
**The figure shows this process for condition 23 ≤ n ≤ 64:**

<img width="692" height="329" alt="image" src="https://github.com/user-attachments/assets/59d60184-dafb-4beb-b059-99afca424734" />

<img width="916" height="354" alt="image" src="https://github.com/user-attachments/assets/efa244c9-2f6c-4412-894b-3dc90ae847c3" />

### **Order of columns**
<pre>
For B-tree, this order is of huge importance:
- the data inside pages will be sorted by the first field, 
- then by the second one, and so on.
</pre>
<img width="750" height="257" alt="image" src="https://github.com/user-attachments/assets/57130a8f-b848-43f0-9bae-2bcd0ca6c934" />

<img width="757" height="260" alt="image" src="https://github.com/user-attachments/assets/04492c84-cc5d-4519-957e-3cd5047085d4" />

<img width="581" height="452" alt="image" src="https://github.com/user-attachments/assets/0c2fdb33-9a5d-4d74-9e0a-fe3b08b0813f" />

## **Index Only Scan hoạt động với Visibility Map**

## **HOT update & index**
<pre>
Nếu update cột không nằm trong bất kỳ index nào, PG có thể làm HOT update (heap-only tuple) 👉 nhanh hơn rất nhiều.

Nếu update cột nằm trong index → phải update index → rất chậm.

=> khi thiết kế index phải cân bằng write cost.
</pre>

## **Multicolumn Index**
<pre>
Khi tạo Index trên nhiều cột (ví dụ: (col1, col2, col3)), thứ tự của các cột là cực kỳ quan trọng. 

Nguyên tắc ưu tiên Trái sang Phải (Leftmost Prefix Rule) là kiến thức nền tảng của Multicolumn Index trong B-Tree

Hoạt động tốt:
- WHERE col1 = 1 AND col2 = 2 AND col3 = 3
- WHERE col1 = 1 AND col2 = 2
- WHERE col1 = 1
- WHERE col1 = 1 ORDER BY col2

Không sử dụng Index hiệu quả:
- WHERE col2 = 2 (vì col1 không được sử dụng)
- WHERE col2 = 2 AND col3 = 3

PostgreSQL quét index từ trái → phải, do đó:
- cột phân loại mạnh nhất nên đặt đầu tiên
- cột lọc theo phạm vi nên để sau

👉 “selectivity cao” đặt trước

Selectivity = mức độ giúp lọc dữ liệu
- Selectivity cao = loại bỏ được rất nhiều rows
- Selectivity thấp = loại bỏ được ít rows

<img width="654" height="338" alt="image" src="https://github.com/user-attachments/assets/4257e37c-4a31-4498-9e3c-5ade3bf687be" />

Thứ tự index chuẩn:
- 1️⃣ cột có nhiều giá trị khác nhau (selectivity cao)
- 2️⃣ cột so sánh bằng (=)
- 3️⃣ cột so sánh phạm vi (BETWEEN, <, >, >=)
</pre>

# **GIN (Generalized Inverted Index)**

Giả sử bạn có một bảng Documents với các hàng sau:
<pre>
Hàng 1: {apple, orange}
Hàng 2: {banana, apple}
Hàng 3: {orange, cherry, apple}
</pre>

GIN trích xuất các thành phần con (keys) và lập danh sách:
<pre>
apple: [Hàng 1, Hàng 2, Hàng 3]
orange: [Hàng 1, Hàng 3]
banana: [Hàng 2]
cherry: [Hàng 3]
</pre>

<img width="833" height="696" alt="image" src="https://github.com/user-attachments/assets/a1df5383-6a06-4961-a460-1a9cb29327af" />

PostgreSQL GIN tổ chức thành 2 phần chính:
<pre>
Thành phần 1: Entry Tree (Phần Màu trắng)
- Đây là một cây B-Tree chứa các từ khóa duy nhất (apple, orange, banana...).
- Nó giúp Postgres tìm cực nhanh xem từ "apple" có tồn tại trong index hay không.
- Nếu tìm "apple", nó sẽ dẫn đến đúng vị trí của từ "apple" trên cây này.
</pre>

<pre>
Thành phần 2: Posting List vs. Posting Tree (Phần Màu đen)
Khi đã tìm thấy từ "apple" ở trên, Postgres cần biết nó nằm ở đâu trong bảng dữ liệu (Heap).
Đây là lúc có hai trường hợp xảy ra:
- TH 1 (Ít dữ liệu - Posting List):
+ Nếu từ "banana" chỉ xuất hiện trong 1-2 hàng, Postgres lưu trực tiếp số hàng [2] ngay dưới chữ "banana".
+ Đây là một danh sách phẳng, đơn giản.
- TH 2 (Quá nhiều dữ liệu - Posting Tree):
+ Nếu từ "apple" xuất hiện trong 1 triệu hàng, cái danh sách [1, 2, 3, ..., 1.000.000] sẽ trở nên quá dài.
+ Nếu muốn tìm "Xem apple có nằm ở hàng thứ 500.000 không?", việc quét từ đầu danh sách sẽ rất chậm.
=> Postgres tự động biến cái danh sách này thành một cái cây B-Tree nhỏ khác (gọi là Posting Tree).
Lúc này, việc tìm kiếm một hàng cụ thể bên trong 1 triệu hàng chỉ tốn vài bước nhảy.
</pre>

# **BRIN (Block Range Index)**