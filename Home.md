https://www.interdb.jp/pg/pgsql01/02.html

# **Database Cluster, Databases and Tables**

**Logical structure of a database cluster**

<img width="688" height="195" alt="image" src="https://github.com/user-attachments/assets/999e415a-8345-43d8-a5b0-13571fd0886e" />

Find database oid: SELECT datname, oid FROM pg_database WHERE datname = 'sampledb';

Find table oid: SELECT relname, oid FROM pg_class WHERE relname = 'sampletbl'


