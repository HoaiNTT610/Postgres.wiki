<pre>
Common causes include:
- Frequent UPDATEs and DELETEs
- Long-running transactions preventing VACUUM from removing dead tuples
- Autovacuum not keeping up
- High update/delete workloads
- Poor vacuum configuration or disabled autovacuum
- Updates that cannot use HOT updates, especially when indexed columns are modified
</pre>