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

### Checkpoints:
The log can't grow forever. Periodically the database flushes modified pages to disk and marks a checkpoint. Recovery starts from there, and older log segments can be deleted or archived.

### Where you'll see it
- PostgreSQL calls it the WAL and also uses it for replication and point-in-time recovery.
- MySQL (InnoDB) has the redo log.
- Redis has a similar append-only file (AOF), though it logs a command after executing it, so it isn't strictly "write-ahead".
- Kafka takes the idea further: the log is the data.

Note: In an interview, you could put it in this way: WAL provides durability and crash recovery (the D in ACID, and it helps with A) by persisting the intent of a change sequentially before updating the data in place.

### Core Components:

 Transaction
     │ 1. append record
     ▼
 WAL buffer (memory) ──2. write + fsync on commit──► WAL segment files (disk)
     │
     │ 3. modify page
     ▼
 Buffer pool (dirty pages) ──4. flush later─────────► Data files (disk)

 ### Log record and LSN
 Each record has 
 <pre> | LSN | prevLSN | txnID | pageID | offset | before | after | CRC |</pre>

 - LSN (Log Sequence Number): an ever-increasing ID, usually the byte position in the log.
 - prevLSN: links to the same transaction's previous record, so it can be undone.
 - type: BEGIN, UPDATE, COMMIT, ABORT, CHECKPOINT or CLR (a record of an undo step).
 - CRC: detects partial or corrupted writes.

 ### The two rules:
 Every data page stores a pageLSN, the LSN of the last change applied to it. The log tracks flushedLSN, how far it is safely on disk.
 - A dirty page can be written to disk only if `pageLSN <= flushedLSN`.
 - A commit is acknowledged only after `commit <= flushedLSN`.

 Note: flushedLSN is the LSN up to which the log is safely on disk. Everything at or belog it survives a crash, while anything after it may still be only in memory and could be lost.
 When the database writes the log buffer to disk and `fsync` succeeds, flushedLSN moves forward.
 - Commit: if your transaction's COMMIT record is LSN 105 and flushedLSN is 103, you don't get "success" yet. The database must flush the log up to 105 first.
 - Writing a data page: if a page's pageLSN is 104 (its latest change is record 104) and flushedLSN is 103, the page can't be written to disk yet. Otherwise a crash could leave a cahgne in the data file with no log record to undo it.