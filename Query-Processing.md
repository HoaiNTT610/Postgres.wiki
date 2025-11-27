https://www.interdb.jp/pg/pgsql03/01.html

<img width="356" height="447" alt="image" src="https://github.com/user-attachments/assets/18b558c0-464a-4fa7-b3e5-456892bb4ff3" />

**Rewriter**

Ví dụ:

<img width="770" height="71" alt="image" src="https://github.com/user-attachments/assets/ac3b1d26-a482-45e0-afb9-302ebc3ee2ac" />

When a query that contains a view: SELECT * FROM employees_list;

<img width="781" height="297" alt="image" src="https://github.com/user-attachments/assets/ef2a84ee-0d60-440d-b501-cc5b28bc771c" />


# **Cost Estimation in Single-Table Query**

In PostgreSQL, there are three kinds of costs: 
- start-up, 
- run 
- and total. 

The total cost is the sum of the start-up and run costs, so only the start-up and run costs are independently estimated.

The start-up cost is the cost expended before the first tuple is fetched. 

For example, the start-up cost of the index scan node is the cost of reading index pages to access the first tuple in the target table.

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

<img width="696" height="234" alt="image" src="https://github.com/user-attachments/assets/8ce81e9b-d8be-4aca-9a4a-34211ac07f4c" />

## **Index Scan**

### **Start-Up Cost**

The start-up cost of the index scan is the cost of reading the index pages to access the first tuple in the target table. 

It is defined by the following equation:

### **Run Cost**

The run cost of the index scan is the sum of the CPU costs and the I/O (input/output) costs of both the table and the index:

<img width="711" height="29" alt="image" src="https://github.com/user-attachments/assets/b0df5640-b392-4ecd-8e29-8dbd9d8231be" />

If the Index-Only Scans, which is described in Section 7.2, can be applied, ’table cpu cost’ and  ’table IO cost’ are not estimated.

The first three costs (i.e., index CPU cost, table CPU cost, and index I/O cost) are shown below:

<img width="700" height="83" alt="image" src="https://github.com/user-attachments/assets/f32d9f9f-0900-4be1-8f2d-a23f6f51997e" />

[cpu_index_tuple_cost] and [random_page_cost] are set in the postgresql.conf file. The defaults are 0.005 and 4.0.

qual_op_cost
 is, roughly speaking, the cost of evaluating the index predicate. The default is 0.0025.

Selectivity
 is the proportion of the search range of the index that satisfies the WHERE clause, it is a floating-point number from 0 to 1.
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


