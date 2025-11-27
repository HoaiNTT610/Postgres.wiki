https://www.interdb.jp/pg/pgsql03/01.html

<img width="356" height="447" alt="image" src="https://github.com/user-attachments/assets/18b558c0-464a-4fa7-b3e5-456892bb4ff3" />


# **Cost Estimation in Single-Table Query**

In PostgreSQL, there are three kinds of costs: 
- start-up, 
- run 
- and total. 

The total cost is the sum of the start-up and run costs, so only the start-up and run costs are independently estimated.

The start-up cost is the cost expended before the first tuple is fetched. 
- For example, the start-up cost of the index scan node is the cost of reading index pages to access the first tuple in the target table.

The run cost is the cost of fetching all tuples.

The total cost is the sum of the costs of both start-up and run costs.

<img width="509" height="107" alt="image" src="https://github.com/user-attachments/assets/36da9313-e661-481d-b4b0-704c4a9f3ff3" />

the start-up and total costs are 0.00 and 145.00

## **Sequential Scan**

In the sequential scan, the start-up cost is equal to 0, and the run cost is defined by the following equation:

<img width="725" height="71" alt="image" src="https://github.com/user-attachments/assets/4e29bddc-76e9-4eea-9d7b-04c01ff8dddc" />

- [seq_page_cost] is set in the postgresql.conf file
- [cpu_tuple_cost] is set in the postgresql.conf file
- [cpu_operator_cost] is set in the postgresql.conf file
- Ntuple and Npage are the numbers of all tuples and all pages of this table: SELECT relpages, reltuples FROM pg_class WHERE relname = 'tbl';

seq_page_cost
- Đây là chi phí ước tính để tải một disk page vào bộ nhớ khi thực hiện một sequential scan.
- Nó đại diện cho chi phí I/O (Input/Output) của việc đọc dữ liệu từ đĩa một cách liên tục

cpu_tuple_cost
- Đây là chi phí ước tính để xử lý mỗi hàng (tuple)
- Nó đại diện cho chi phí CPU cần thiết để xử lý một hàng dữ liệu đã nằm trong bộ nhớ, bao gồm việc kiểm tra điều kiện WHERE trên hàng đó

cpu_operator_cost
- Đây là chi phí ước tính để thực hiện mỗi toán tử (operator) hoặc hàm trong một truy vấn (ví dụ: các phép so sánh =, >, các hàm toán học, v.v.).
- Nó đại diện cho chi phí CPU để thực hiện các phép tính và logic trong truy vấn


<img width="696" height="234" alt="image" src="https://github.com/user-attachments/assets/8ce81e9b-d8be-4aca-9a4a-34211ac07f4c" />


## **Index Scan**

**Start-Up Cost**

The start-up cost of the index scan is the cost of reading the index pages to access the first tuple in the target table. 

It is defined by the following equation:

<img width="688" height="34" alt="image" src="https://github.com/user-attachments/assets/d4d3f1f8-9427-4e36-9ad6-9deca4df7620" />

- Hindex  is the height of the index tree
- Nindex,page  and  Nindex,tuple   :   SELECT relpages, reltuples FROM pg_class WHERE relname = 'tbl_data_idx';

**Run Cost**

The run cost of the index scan is the sum of the CPU costs and the I/O (input/output) costs of both the table and the index:

<img width="711" height="29" alt="image" src="https://github.com/user-attachments/assets/b0df5640-b392-4ecd-8e29-8dbd9d8231be" />

- If the Index-Only Scans, ’table cpu cost’ and  ’table IO cost’ are not estimated.

<img width="700" height="83" alt="image" src="https://github.com/user-attachments/assets/f32d9f9f-0900-4be1-8f2d-a23f6f51997e" />

[cpu_index_tuple_cost] and [random_page_cost] are set in the postgresql.conf file

qual_op_cost is, roughly speaking, the cost of evaluating the index predicate

Selectivity is the proportion of the search range of the index that satisfies the WHERE clause, it is a floating-point number from 0 to 1.
- (Selectivity × Ntuple) means the number of the table tuples to be read;
- ( Selectivity × Nindex,page) means the number of the index pages to be read.

## **Sort**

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

## **Cardinality Estimation**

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

### **In-Memory Hash Join**

### **Hybrid Hash Join with Skew**

### **Index Scans in Hash Join**

## **Join Access Paths and Join Nodes**

### **Join Access Paths**

### **Join Nodes**

# **Creating the Plan Tree of Multiple-Table Query**

## **Preprocessing**

## **Getting the Cheapest Path**

### **Processing in Level 1**

### **Processing in Level 2**

## **Getting the Cheapest Path of a Triple-Table Query**

# **Parallel Query**

