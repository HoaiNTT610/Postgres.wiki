https://www.interdb.jp/pg/pgsql03/01.html

<img width="356" height="447" alt="image" src="https://github.com/user-attachments/assets/18b558c0-464a-4fa7-b3e5-456892bb4ff3" />


# **Cost Estimation- Query**

In PostgreSQL, there are three kinds of costs: 

## **start-up Cost:**
<pre>
Start-up Cost là một thành phần quan trọng trong bộ đếm chi phí của Query Planner
Start-up là cost trước khi bản ghi đầu tiên được trả về, gồm
- Quá trình chuẩn bị tài nguyên (Resource Allocation)
+ Cấp phát bộ nhớ
+ Khởi tạo cấu trúc dữ liệu
- Các thao tác "Chặn" (Blocking Operations)
+ Đây là nguyên nhân lớn nhất gây ra Start-up cost cao.
+ Một số thuật toán yêu cầu phải đọc toàn bộ dữ liệu đầu vào trước khi tính ra bản ghi đầu tiên:
    ++ Sort
    ++ Hash Building
    ++ Aggregation
</pre>

Trình tối ưu hóa (Optimizer) dựa vào Start-up cost để đưa ra quyết định:
<pre>
Nếu LIMIT 1:
- Postgres sẽ ưu tiên các kế hoạch có Start-up cost thấp.
- Điển hình là Index Scan
+ Index Scan có thể truy cập trực tiếp vào cây chỉ mục và lấy ra dòng đầu tiên gần như ngay lập tức
+ Ngược lại, một phép Sort có Start-up cost rất cao vì:
    ++ phải đọc và sắp xếp xong toàn bộ dữ liệu rồi mới đưa ra được dòng đầu tiên

Nếu lấy toàn bộ triệu dòng dữ liệu:
- Postgres sẽ ưu tiên Total cost thấp, ngay cả khi Start-up cost có cao hơn một chút
</pre>

Optimizer sử dụng một tham số gọi là cursor_tuple_fraction (mặc định là 0.1) để ước tính chi phí khi không lấy hết dữ liệu

<img width="712" height="65" alt="image" src="https://github.com/user-attachments/assets/4cd07c7f-1369-4e34-9e29-9e5026481ca0" />


## **run Cost:**

toàn bộ chi phí mà CPU và I/O để xử lý và trả về tất cả các dòng dữ liệu (tuples)
<pre>
Chi phí này không xảy ra một lần mà nó tỉ lệ thuận với số lượng bản ghi (N).
Càng nhiều bản ghi cần xử lý, Run Cost càng lớn.
Nó bao gồm các hoạt động lặp đi lặp lại:
- I/O Cost:
+ Đọc các block dữ liệu tiếp theo từ đĩa hoặc bộ nhớ đệm (Buffer Cache).
- CPU Cost: * Kiểm tra điều kiện lọc (WHERE clause) cho từng bản ghi.
+ Tính toán các hàm hoặc biểu thức trong phần SELECT.
+ Chuyển đổi dữ liệu từ định dạng lưu trữ sang định dạng trả về cho người dùng.
</pre>

Các yếu tố ảnh hưởng đến Run Cost
<pre>
Optimizer tính toán Run Cost dựa trên các tham số cấu hình (Cost Factors):
- seq_page_cost / random_page_cost:
+ Chi phí đọc một trang dữ liệu từ đĩa.
+ Quét tuần tự (Sequential) thường rẻ hơn quét ngẫu nhiên (Random) trên ổ cứng HDD.
- cpu_tuple_cost:
+ Chi phí CPU để xử lý một bản ghi (trích xuất dữ liệu từ trang).
- cpu_operator_cost:
+ Chi phí để kiểm tra một điều kiện (ví dụ: WHERE age > 25).
- cpu_index_tuple_cost:
+ Chi phí CPU để xử lý một mục nhập trong Index.
</pre>

## **total Cost**

is the sum of the start-up and run costs

Ex: the start-up cost: 0.00 and total cost: 145.00

<img width="509" height="107" alt="image" src="https://github.com/user-attachments/assets/36da9313-e661-481d-b4b0-704c4a9f3ff3" />



# **Cost Estimation- Sequential Scan**

**the start-up cost is 0**

and **the run cost** is defined by the following equation:

<img width="725" height="71" alt="image" src="https://github.com/user-attachments/assets/4e29bddc-76e9-4eea-9d7b-04c01ff8dddc" />

Trong đó:

<img width="546" height="39" alt="image" src="https://github.com/user-attachments/assets/45c2b099-50b2-44ee-a661-277cfd40a96b" />

<img width="349" height="40" alt="image" src="https://github.com/user-attachments/assets/ddc6927f-be0c-4629-8591-da2117889ef6" />

- [seq_page_cost], [cpu_tuple_cost] and [cpu_operator_cost] :  are set in the postgresql.conf file
- Ntuple and Npage : SELECT relpages, reltuples FROM pg_class WHERE relname = 'tbl';

seq_page_cost
- Đây là chi phí ước tính để tải một disk page vào bộ nhớ khi thực hiện một sequential scan.
- Nó đại diện cho chi phí I/O (Input/Output) của việc đọc dữ liệu từ đĩa một cách liên tục

cpu_tuple_cost
- Đây là chi phí ước tính để xử lý mỗi hàng (tuple)
- Nó đại diện cho chi phí CPU cần thiết để xử lý một hàng dữ liệu đã nằm trong bộ nhớ, bao gồm việc kiểm tra điều kiện WHERE trên hàng đó

cpu_operator_cost
- Đây là chi phí ước tính để thực hiện mỗi toán tử (operator) hoặc hàm trong một truy vấn (ví dụ: các phép so sánh =, >, các hàm toán học, v.v.).
- Nó đại diện cho chi phí CPU để thực hiện các phép tính và logic trong truy vấn

**Ex:**

<img width="696" height="234" alt="image" src="https://github.com/user-attachments/assets/8ce81e9b-d8be-4aca-9a4a-34211ac07f4c" />


# **Cost Estimation- Index Scan**

## **Start-Up Cost**

Hầu hết các index trong Postgres là cấu trúc cây B-Tree.

Truy quét cấu trúc cây (B-Tree Traversal)
<pre>
Để tìm một giá trị, Executor không đọc từ đầu đến cuối mà phải "nhảy" qua các tầng của cây:
- Root Node: Đọc nút gốc để biết hướng đi.
- Intermediate Nodes: Đi qua các nút trung gian.
- Leaf Node: Tìm đến trang lá (leaf page) chứa con trỏ (pointer) trỏ đến dữ liệu thực tế trên bảng (Heap).
</pre>

Chi phí CPU để so sánh (Key Comparison)
<pre>
Chi phí này phụ thuộc vào độ sâu (height) của cây Index.
- Cây càng sâu (bảng càng lớn), Start-up cost sẽ tăng nhẹ.
</pre>

Truy cập ngẫu nhiên (Random I/O)
<pre>
Tại mỗi nút của cây, CPU phải thực hiện các phép so sánh để quyết định rẽ sang nhánh nào.
- Nếu WHERE id = 100, CPU sẽ so sánh số 100 với các giá trị định hướng trong Index.
- Chi phí này được tính dựa trên tham số cpu_operator_cost.
</pre>

<img width="688" height="34" alt="image" src="https://github.com/user-attachments/assets/d4d3f1f8-9427-4e36-9ad6-9deca4df7620" />

- Hindex  is the height of the index tree
- Nindex,page  and  Nindex,tuple   :   SELECT relpages, reltuples FROM pg_class WHERE relname = 'tbl_data_idx';

## **Run Cost**

The run cost: is the sum of the CPU costs and the I/O (input/output) costs of both the table and the index:

<img width="711" height="29" alt="image" src="https://github.com/user-attachments/assets/b0df5640-b392-4ecd-8e29-8dbd9d8231be" />

- If the Index-Only Scans, ’table cpu cost’ and  ’table IO cost’ are not estimated.

<img width="700" height="83" alt="image" src="https://github.com/user-attachments/assets/f32d9f9f-0900-4be1-8f2d-a23f6f51997e" />

[cpu_index_tuple_cost] and [random_page_cost] are set in the postgresql.conf file

qual_op_cost is, roughly speaking, the cost of evaluating the index predicate

Selectivity is the proportion of the search range of the index that satisfies the WHERE clause, it is a floating-point number from 0 to 1.
- (Selectivity × Ntuple) means the number of the table tuples to be read;
- ( Selectivity × Nindex,page) means the number of the index pages to be read.

# **Cost Estimation- Sort**

Trong PostgreSQL, thao tác Sort là một ví dụ điển hình về một "Blocking Operation".
- nó yêu cầu phải xử lý toàn bộ dữ liệu đầu vào trước khi có thể trả ra kết quả đầu tiên

In the sorting operation, 
- if all tuples to be sorted can be stored in work_mem, the quicksort algorithm is used. 
- Otherwise, a temporary file is created and the file merge sort algorithm is used.

The start-up cost of the sort path is the cost of sorting the target tuples. Therefore, the cost is  O(Nsort × log2(Nsort))
- Nsort is the number of the tuples to be sorted. 
- The run cost of the sort path is the cost of reading the sorted tuples. 
- Therefore the cost is O(Nsort)
 
The start-up cost is defined in the following equation:

<img width="511" height="36" alt="image" src="https://github.com/user-attachments/assets/fd186637-d25c-4ac2-99f6-05514f8e5b0c" />

- C is the total cost of the last scan, that is, the total cost of the index scan
- Nsort is the number of tuples to be sorted. 
- comparison_cost is defined in 2 × cpu_operator_cost

The run cost is the cost of reading sorted tuples in the memory.

<img width="324" height="38" alt="image" src="https://github.com/user-attachments/assets/5924a15a-6a64-41dd-b1a8-b595f9799717" />

## Quicksort

## Thuật toán Top-N Heapsort

# **Cardinality Estimation**

While PostgreSQL internally uses Selectivity, the database field generally focuses on Cardinality. 

Cardinality is an integer and the relationship between Selectivity and Cardinality is defined as:

<img width="226" height="59" alt="image" src="https://github.com/user-attachments/assets/40eae5a7-ce18-47d3-86f3-16705c059e72" />

Ntuple is the total number of tuples (rows) in the table. Cardinality will be used primarily going forward.

# **Creating the Plan Tree of a Single-Table Query**

The planner in PostgreSQL performs three steps, as shown below:
- Carry out preprocessing.
- Get the cheapest access path by estimating the costs of all possible access paths.
- Create the plan tree from the cheapest path.

# **Executor Performance**

## **How the Executor Performs**

In single-table queries, the executor takes the plan nodes in an order from the end of the plan tree to the root and then invokes the functions that perform the processing of the corresponding nodes

Figure 3.16 illustrates how the sort processing works.

<img width="800" height="248" alt="image" src="https://github.com/user-attachments/assets/9e256c35-68df-4319-b2fb-1b72f2980429" />

From the Executor’s perspective, it starts a SortNode, runs a SeqScan within the SortNode to obtain tuples sequentially, and then sorts these tuples in memory (work_mem).

### **Scanning Functions**

data tuples are stored in 8KB physical blocks.

To access a single data tuple, the Executor must traverse many layers
- such as Buffer Manage
- such as Concurrency Control

the access method differs depending on whether the data block belongs to a table or an index

### **Temporary Files**

Although the executor uses the work_men and temp_buffers, which are allocated in the memory, for query processing, it uses temporary files if the processing cannot be performed within the memory alone

## **Aggregate Functions**

Figure 3.18 orverviews how the aggregate function is processed.

<img width="679" height="260" alt="image" src="https://github.com/user-attachments/assets/fa787b87-a055-4b26-bf6e-4403e3c26039" />

# **Join Operations**

## **Nested Loop Join**

The nested loop join does not need any start-up operation, so the start-up cost is 0

The run cost of the nested loop join is proportional to the product of the sizes of the outer and inner tables

<img width="793" height="34" alt="image" src="https://github.com/user-attachments/assets/855217e5-161b-4c8e-b318-3cdc6bf074f3" />

Couter and Cinner are the scanning costs of the outer table and the inner table, respectively.

<img width="604" height="183" alt="image" src="https://github.com/user-attachments/assets/39e2163d-68f5-410b-93ef-6c429365b6f3" />

### **Materialized Nested Loop Join**

The nested loop join described above has to scan all the tuples of the inner table whenever each tuple of the outer table is read. 

Since scanning the entire inner table for each outer table tuple is a costly process, PostgreSQL supports the materialized nested loop join to reduce the total scanning cost of the inner table.

Before running a nested loop join, the executor writes the inner table tuples to the work_mem or a temporary file by scanning the inner table once using the temporary tuple storage module described in  below.

This has the potential to process the inner table tuples more efficiently than using the buffer manager, especially if at least all the tuples are written to work_mem.

Figure 3.20 illustrates how the materialized nested loop join performs. Scanning materialized tuples is internally called rescan.

<img width="811" height="269" alt="image" src="https://github.com/user-attachments/assets/cdc6317e-bf0c-46e1-abee-84565b91ab49" />

PostgreSQL internally provides a temporary tuple storage module for materializing tables, creating batches in hybrid hash join and so on. This module is composed of the functions defined in [tuplestore.c](https://github.com/postgres/postgres/blob/master/src/backend/utils/sort/tuplestore.c), and they store and read a sequence of tuples to/from work_mem or temporary files. The decision of whether to use the work_mem or temporary files depends on the total size of the tuples to be stored.

Materialize:
- the start-up cost is 0
- The run cost is defined by the following equation: 

<img width="375" height="38" alt="image" src="https://github.com/user-attachments/assets/d70a597a-640e-4cfe-8184-0783c781ce30" />

(Materialized) Nested Loop:
- the start-up cost is 0
- The run cost is:

<img width="591" height="74" alt="image" src="https://github.com/user-attachments/assets/f0e29aab-e01e-4e84-b9b4-45624d23b933" />

### **Indexed Nested Loop Join**

If there is an index on the inner table that can be used to look up the tuples satisfying the join condition for each tuple of the outer table, the planner will consider using this index for directly searching the inner table tuples instead of sequential scanning. This variation is called indexed nested loop join; see Figure 3.21. Despite the name, this algorithm can process all the tuples of the outer table in a single loop, so it can perform the join operation efficiently.

<img width="777" height="284" alt="image" src="https://github.com/user-attachments/assets/74c70af4-343b-472e-b35f-f69fb262e910" />

### **Other Variations**

If there is an index of the outer table and its attributes are involved in the join condition, it can be used for index scanning instead of the sequential scan of the outer table. In particular, if there is an index whose attribute can be used as an access predicate in the WHERE clause, the search range of the outer table is narrowed. This can drastically reduce the cost of the nested loop join.

PostgreSQL supports three variations of the nested loop join with an outer index scan. See Figure 3.22.

<img width="794" height="162" alt="image" src="https://github.com/user-attachments/assets/61e8a4d3-2e0b-4a2d-b918-5b8888566ae2" />

## **Merge Join**

<img width="807" height="224" alt="image" src="https://github.com/user-attachments/assets/bd16d00d-bd61-4815-8a10-5a1b308558db" />

### **Materialized Merge Join**

Same as in the nested loop join, the merge join also supports the materialized merge join to materialize the inner table to make the inner table scan more efficient.

<img width="813" height="261" alt="image" src="https://github.com/user-attachments/assets/f1468d33-e54e-460f-b26d-2cbde2ba65b5" />

### **Other Variations**

Similar to the nested loop join, the merge join in PostgreSQL also has variations based on which the index scanning of the outer table can be carried out.

<img width="839" height="262" alt="image" src="https://github.com/user-attachments/assets/73e58f3e-f269-4fb8-aad7-adab7784922f" />


## **Hash Join**

The hash join in PostgreSQL behaves differently depending on the sizes of the tables.
- If the target table is small enough (more precisely, the size of the inner table is 25% or less of the work_mem), it will be a simple two-phase in-memory hash join. 
- Otherwise, the hybrid hash join is used with the skew method.

### **In-Memory Hash Join**

This in-memory hash join is processed in the work_mem, and the hash table area is called a batch in PostgreSQL. 

A batch has hash slots, internally called buckets

The in-memory hash join has two phases: the build and the probe phases. 
- In the build phase, all tuples of the inner table are inserted into a batch; 
- in the probe phase, each tuple of the outer table is compared with the inner tuples in the batch and joined if the join condition is satisfied.

<img width="829" height="283" alt="image" src="https://github.com/user-attachments/assets/824474b7-1e83-4449-8d15-6f5ba68afaec" />

(1) Create a batch on work_mem.
- In this example, the batch has 8 buckets

(2) Insert the first tuple of the inner table into the corresponding bucket of the batch.
- 1.Calculate the hash-key of the first tuple’s attribute that is involved in the join condition.
- In this example, the hash-key of the attribute ‘attr1’ of the first tuple, because the WHERE clause is ‘inner.attr1 = outer.attr2’.
- 2.Insert the first tuple into the corresponding bucket.
- Assume that the hash-key of the first tuple is ‘0x000…001’, the last three bits are ‘001’. 
- In this case, this tuple is inserted into the bucket whose key is ‘001’.

In this document, this insertion operation to build a batch is represented by this operator: ⊕

(3) Insert the remaining tuples of the inner table

<img width="529" height="276" alt="image" src="https://github.com/user-attachments/assets/b53c8066-a5e8-40eb-9d53-17d5e5f451c9" />

(4) Probe the first tuple of the outer table.
- 1.Calculate the hash key of the first tuple’s attribute that is involved in the join condition of the outer table.
- In this example, assume that the hash-key of the first tuple’s attribute ‘attr2’ is ‘0x000…100’; 
- the last three bits are ‘100’.
- 2.Compare the first tuple of the outer table with the inner tuples in the batch and join tuples if the join condition is satisfied.
- Because the last three bits of the hash-key of the first tuple are ‘100’, the executor retrieves the tuples belonging to the bucket whose key is ‘100’ and compares both values of the respective attributes of the tables specified by the join condition (defined by the WHERE clause).
- If the join condition is satisfied, the first tuple of the outer table and the corresponding tuple of the inner table will be joined. 
- Otherwise, the executor does nothing.
- In this example, the bucket whose key is ‘100’ has Tuple_C. 
- If the attr1 of Tuple_C is equal to the attr2 of the first tuple (Tuple_W), then Tuple_C and Tuple_W will be joined and saved to memory or a temporary file.

In this document, such operation to probe a batch is represented by the operator: ⊗
 
(5) Probe the remaining tuples of the outer table.


### **Hybrid Hash Join with Skew**

When the tuples of the inner table cannot be stored in one batch in work_mem
- PostgreSQL uses the hybrid hash join with the skew algorithm, which is a variation based on the hybrid hash join.

In the **first build and probe phases**, PostgreSQL prepares multiple batches

At this stage
- only one batch is allocated in work_mem
- and the other batches are created as temporary files
- The tuples belonging to these batches are written to the corresponding files and saved using the temporary tuple storage feature

<img width="431" height="322" alt="image" src="https://github.com/user-attachments/assets/c3965f98-1233-40b3-90c2-f4b1f4056190" />

In the hybrid hash join
- the build and probe phases are performed the same number of times as the number of batches, because the inner and outer tables are stored in the same number of batches. 
- In the first round of the build and probe phases, not only is every batch created, but also the first batches of both the inner and the outer tables are processed. 
- On the other hand, the processing of the second and subsequent rounds needs writing and reloading to/from the temporary files, so these are costly processes. 
- Therefore, PostgreSQL also prepares a special batch called skew to process many tuples more efficiently in the first round.

The skew batch stores the inner table tuples that will be joined with the outer table tuples whose MCV values of the attribute involved in the join condition are relatively large. 

However, this explanation may not be easy to understand, so it will be explained using a specific example.

Assume that there are two tables: customers and purchase_history.
- The customers’ table has two attributes: ’name’ and ‘address’.
- the purchase_history table has two attributes: ‘customer_name’ and ‘purchased_item’.
- The customers’ table has 10,000 rows, and the purchase_history table has 1,000,000 rows.
- The top 10% customers have purchased 70% of all items.

If the customers’ table is inner and the purchase_history is outer, the top 10% of customers are stored in the skew batch using the MCV values of the purchase_history table. 
- Note that the outer table’s MCV values are referenced to insert the inner table tuples into the skew batch. 
- In the probe phase of the first round, 70% of the tuples of the outer table (purchase_history) will be joined with the tuples stored in the skew batch. - This way, the more non-uniform the distribution of the outer table, the more tuples of the outer table can be processed in the first round.

<img width="850" height="320" alt="image" src="https://github.com/user-attachments/assets/01d1a663-f419-4545-ac48-91dcbfde4a62" />

(1) Create a batch and a skew batch on work_mem.

(2) Create temporary batch files for storing the inner table tuples.
- In this example, three batch files are created because the inner table will be divided into four batches.

(3) Perform the build operation for the first tuple of the inner table.

The detail are described below:
- If the first tuple should be inserted into the skew batch, do so. Otherwise, proceed to 2.
- In the example explained above, if the first tuple is one of the top 10% customers, it is inserted into the skew batch.
- Calculate the hash key of the first tuple and then insert it into the corresponding batch.

(4) Perform the build operation for the remaining tuples of the inner table.

<img width="800" height="215" alt="image" src="https://github.com/user-attachments/assets/34456242-b383-44fb-8a08-540a4f13c725" />

(5) Create temporary batch files for storing the outer table tuples.

(6) If the MCV value of the first tuple is large, perform a probe operation with the skew batch. Otherwise, proceed to (7).
- In the example explained above, if the first tuple is the purchase data of the top 10% customers, it is compared with the tuples in the skew batch.

(7) Perform the probe operation of the first tuple.

Depending on the hash-key value of the first tuple, the following process is performed:
- If the first tuple belongs to Batch_0, perform the probe operation.
- Otherwise, insert into the corresponding batch.

(8) Perform the probe operation from the remaining tuples of the outer table.
- Note that, in this example, 70% of the tuples of the outer table have been processed by the skew in the first round without writing and reading to/from temporary files.

<img width="823" height="238" alt="image" src="https://github.com/user-attachments/assets/416add96-493a-4719-b1a7-f9461e1de90b" />

(9) Remove the skew batch and clear Batch_0 to prepare the second round.

(10) Perform the build operation from the batch file ‘batch_1_in’.

(11) Perform the probe operation for tuples which are stored in the batch file ‘batch_1_out’.

<img width="564" height="140" alt="image" src="https://github.com/user-attachments/assets/a64d2813-587e-42c9-b2d8-dfdd240579d3" />

(12) Perform build and probe operations using batch files ‘batch_2_in’ and ‘batch_2_out’.

(13) Perform build and probe operations using batch files ‘batch_3_in’ and ‘batch_3_out’.

# **Parallel Query**

## **Overview**

<img width="622" height="522" alt="image" src="https://github.com/user-attachments/assets/1ac0007c-f549-4e1a-8277-5ffd0fc07ce7" />

Leader Creates Plan:
- The optimizer creates a plan that can be executed in parallel.

Leader Stores Shared information:
- To execute the plan on both the Leader and Worker nodes, the Leader stores necessary information in its Dynamic Shared Memory (DSM) area

Leader Creates Workers.

Worker Sets up State:
- Each worker reads the stored shared information to sets up its state, ensuring a consistent execution environment with the Leader.

Worker Scans rows and Returns results.

Leader Gathers results.

After the query finishes, the Workers are terminated, and the Leader releases the DSM area.

### **Creating Parallel Plan**

Parallel Query is not always considered. 

If the table size to be scanned is greater than or equal to [min_parallel_table_scan_size] (default is 8MB), or if the index size to be scanned is greater than or equal to [min_parallel_index_scan_size] (default is 512kB), the optimizer will consider Parallel Query.

### **Storing Shared Information**

To execute the query collaboratively with the Workers, the Leader stores information to be shared with the Workers in its DSM (Dynamic Shared Memory) area.

The Leader and Workers share two types of information: execution state and query.

**Execution State:**

The environment information necessary for the Leader and Workers to execute the same query consistently

This includes information such as:
- All configuration parameters (GUC)
- The transaction snapshot, the current subtransaction’s XID
- The set of libraries dynamically loaded by dfmgr.c

**Query:**

This includes information such as:
- PlannedStmt
- ParamListInfo
- The Description structures of nodes executed by Worker
- The instrumentation and usage information for reporting purposes.

Additionally, the Leader creates a TupleQueue on DSM to read the Worker’s results.

### **Creating Workers**

The number of Workers planned in the query plan may differ from the actual number of Workers running. 

This is because the maximum number of Workers is limited by [max_parallel_workers], and there may not be enough available Workers due to other parallel query processes.

### **Setting Up Workers**

Upon startup, a Worker reads the shared Execution State and Query information prepared by the Leader.

By setting the Execution State information, the Worker can execute the query in the same environment as the Leader.

When reading the Query information, the [ExecSerializePlan()] function is used to generate and save a plan tree for the Worker based on the PlannedStmt. 

Specifically, a new sub-plan tree (typically a Gather node sub-plan tree) where parallel_safe is True is generated as the Worker’s plan tree.

### **Scanning Rows and Returning Results**

the Executor’s methods for accessing individual data tuples are highly abstracted. This principle extends to Parallel Queries.

Although a detailed explanation is omitted, since the Leader and Workers share the query execution environment via DSM, a single sequential scan can be executed in parallel by the Leader and Workers calling the SeqNext() function.

Similarly, results are returned to the Gather node via a TupleQueue on DSM.

### **Gathering Results**

## **Parallel Join**

Parallel Query in PostgreSQL supports nested-loop joins, merge joins, and hash joins.

### **Nested Loop Join**

In a nested loop join, the inner table is always processed for all rows, not in parallel.

Therefore, for example, in a materialized nested loop join, each Worker must materialize the inner table independently, which is inefficient.

<img width="622" height="621" alt="image" src="https://github.com/user-attachments/assets/2667bf74-a408-4609-a529-96fd7587733a" />

On the other hand, in an Indexed Nested Loop Join, the inner table can be scanned in parallel by the Workers, making it more efficient.

<img width="685" height="552" alt="image" src="https://github.com/user-attachments/assets/e48f4b94-d2d4-4ee4-87dd-b770a4a5e599" />

### **Merge Join**

Like nested loop joins, a merge join always processes the inner table for all rows, not in parallel. Therefore, each Worker performs the sorting process of the inner table independently.

However, if the inner table is accessed using an index scan, the join operation can be performed efficiently, similar to an Indexed Nested Loop Join.

### **Hash Join**

## **Parallel Aggregate**

Almost aggregate functions in PostgreSQL can be also processed in parallel. Whether an aggregate function can be parallelized depends on whether Partial Mode is set to YES 

When the predicted number of target rows is small:
- Scanned rows from each Worker, processed by the parallel (seq) scan node, are gathered at the gather node.
- These gathered rows are then aggregated at the aggregate node.

When the predicted number of target rows is large:
- Scanned rows from each Worker, processed by the parallel sequential scan node, are partially aggregated at the aggregate node.
- These intermediate aggregated results are gathered at the gather node.
- They are then finally aggregated at the finalize aggregate node.

# **PostgreSQL Optimizer**

Optimizer (bộ tối ưu hóa truy vấn) trong PostgreSQL là thành phần chịu trách nhiệm:
- Phân tích truy vấn SQL.
- Sinh các kế hoạch thực thi (execution plans) tương đương.
- Ước lượng chi phí (cost) của từng plan.
- Chọn plan có chi phí thấp nhất để gửi cho executor thực thi.