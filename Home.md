https://www.interdb.jp/pg/pgsql01/02.html

# **Database Cluster, Databases and Tables**

**Logical structure of a database cluster**

<img width="688" height="195" alt="image" src="https://github.com/user-attachments/assets/999e415a-8345-43d8-a5b0-13571fd0886e" />

Find database oid: SELECT datname, oid FROM pg_database WHERE datname = 'sampledb';

Find table oid: SELECT relname, oid FROM pg_class WHERE relname = 'sampletbl'

**Physical Structure of Database Cluster**

variable PGDATA: thư mục hiện tại của Database Cluster

<img width="800" height="429" alt="image" src="https://github.com/user-attachments/assets/6d05e3d0-6d0d-47cc-b548-85f4229645a2" />

When the file size of tables and indexes exceeds 1GB, PostgreSQL creates a new file named like relfilenode.1 and uses it. 
- If the new file is filled up, PostgreSQL will create another new file named like relfilenode.2 and so on.

<img width="635" height="84" alt="image" src="https://github.com/user-attachments/assets/b61c4c8f-86c0-4355-8d82-07028aab7f30" />

each table has two associated files:
- suffixed with ‘_fsm’: free space map
- suffixed with ‘_vm’: visibility map

**Tablespaces**

A tablespace is an additional data area outside the base directory

<img width="721" height="412" alt="image" src="https://github.com/user-attachments/assets/50ae4613-6de4-48b5-bc6a-cc4ea7cb50ab" />

A tablespace is a disk location where the physical data files of database objects (tables, indexes, sequences, etc.) are stored

PostgreSQL comes with two default tablespaces:
 - The pg_default tablespace is where PostgreSQL stores all database objects (tables, indexes, sequences, etc.) unless you explicitly specify a different tablespace.
- The pg_global tablespace stores shared system catalogs that are global to all databases within a single PostgreSQL instance.

**Layout of a Heap Table File**

Inside a data file (heap table, index, free space map, and visibility map), it is divided into pages (or blocks)
- fixed length of a page: default 8192 bytes (8 KB)
- The pages are numbered sequentially from 0, and these numbers are called block numbers. 
- If the file is full, PostgreSQL adds a new empty page to the end of the file to increase the file size.

<img width="815" height="359" alt="image" src="https://github.com/user-attachments/assets/7678cf0f-a81a-4353-9bfc-6a983ab153cc" />

**Writing and Reading Tuples**

**Writing Heap Tuples**
