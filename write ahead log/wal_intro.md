## Write-Ahead Log (WAL)
A write-ahead log(WAL) is an append-only file where a database records every change before applying it to the actual data files. The rule is: log first, modify later.

### The problem it solves
Say you are transferring Rs.500 from account A to B, and the server crashes after debiting A but before crediting B. Without a record of what was in progress, the database is left inconsistent and the money is gone.

### How it works:
1. A transaction changes data.
2. The database appends a record of the change to the WAL, such as "txn 42: A from 1000 to 500, B from 200 to 700".
3. On commit, it forces the log to disk (fsync). Only then does it tell the client the commit succeeded.
4. The actual data pages are updated in memory and written to disk later, in the background.
5. After a crash, the database replays the log to redo committed changes that hadn't reached the data files. Incomplete transactions are rolled back or ignored.

### Why not write the data files directly?
- Appending to a log is sequential I/O, while updating data pages means scattered random writes. Sequential is much faster.
- Many transactions can share a single `fsync` (group commit), which improves throughput.
- A page write can be interrupted halfway, and the log gives you what you need to repair it.