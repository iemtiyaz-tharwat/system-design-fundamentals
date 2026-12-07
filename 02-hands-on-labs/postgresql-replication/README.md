# Lab: PostgreSQL Streaming Replication

## Objective
Explore a PostgreSQL primary/standby setup, verify streaming replication, observe replication lag, test standby read-only behavior, perform a controlled failover, and restore data from a backup.

## Environment
- Lab directory: `/root/replication`
- Containers: `pg-primary`, `pg-replica`
- Ports: primary `5432`, replica `5433`
- The `photos` table in this lab has `id`, `title`, and `url` columns.

## What I did

### 1. Verified the replication connection
On the primary, inspected connected replicas:

```sql
SELECT client_addr, state
FROM pg_stat_replication;
```

On the standby, checked recovery mode:

```sql
SELECT pg_is_in_recovery();
```

The standby returned `t`, confirming that it was operating as a recovery/standby server.

### 2. Tested write propagation
Inserted a row on the primary:

```sql
INSERT INTO photos (title, url)
VALUES ('Replication test photo', 'https://example.com/photo.jpg');
```

Then queried the replica and confirmed that the row appeared there.

### 3. Observed replication lag
Ran the provided burst-write script:

```bash
/root/replication/burst-writes.sh
```

Compared row counts on the primary and replica. During the burst, the primary temporarily had more rows—for example, `14601` vs. `14401` and `18401` vs. `18201`. Later, the counts converged at `21001`.

This demonstrated that the replica could temporarily lag behind the primary and catch up afterward.

### 4. Confirmed that the standby is read-only
Attempted an INSERT on the standby and received:

```text
ERROR: cannot execute INSERT in a read-only transaction
```

This confirmed the standby's read-only behavior before promotion.

### 5. Performed failover
The lab instructions emphasized that the old primary must be stopped before promoting the replica, to avoid two writable databases (split brain).

Stopped the old primary:

```bash
docker stop pg-primary
```

Then ran the provided promotion script:

```bash
/root/replication/promote.sh
```

After promotion, `SELECT pg_is_in_recovery();` on the promoted replica returned `f`, indicating it was no longer in standby recovery mode.

### 6. Reset and restored the lab data
Used the provided reset script:

```bash
/root/replication/reset-pair.sh
```

Verified that the pair returned to a streaming setup. The initial dataset contained 1000 rows.

Deleted the rows on the primary:

```sql
DELETE FROM photos;
```

The command returned `DELETE 1000`, and the replica also showed zero rows because the deletion was replicated.

Then ran the provided restore script:

```bash
/root/replication/restore-backup.sh
```

The expected restored dataset contained 1000 rows on both sides.

## What I observed and learned
- A primary/standby setup separates write responsibility from read-serving capacity.
- Streaming replication copies changes from the primary to the standby.
- Replication can lag; a read from a replica may temporarily return older data.
- A standby is read-only until it is promoted.
- Failover requires careful ordering. Promoting a replica while the old primary is still writable risks split brain.
- Replication is not a backup. The `DELETE` operation was copied to the replica, demonstrating that replicas also reproduce destructive changes.
- Backup recovery is a separate mechanism for restoring data after loss or accidental changes.

## Key takeaway
Replication supports read scaling and recovery from primary failure, but it does not replace independent backups. A reliable design must account for lag, promotion, split-brain prevention, and restore procedures.

## Screenshots
Add the original screenshots captured during the lab to this folder.

![Primary and standby replication checks](screenshots/01-replication-status.png)
