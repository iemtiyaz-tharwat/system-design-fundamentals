# Lab: PostgreSQL Indexing

## Objective
Investigate the execution plan of a query against the `photos` table, then create a B-tree index to improve lookups by `user_id`.

## Environment
- Database: `photoapp`
- Table: `photos`
- Query under investigation:

```sql
EXPLAIN ANALYZE
SELECT count(*)
FROM photos
WHERE user_id = 42;
```

## What I did
1. Ran `EXPLAIN ANALYZE` to inspect how PostgreSQL executed the query.
2. Inspected the scan node and the `Rows Removed by Filter` value to understand how many rows were examined and discarded.
3. Created a B-tree index on `user_id`:

```sql
CREATE INDEX idx_photos_user_id
ON photos USING btree (user_id);
```

4. Re-ran the query plan to inspect the effect of the index.

## What I observed and learned
- A sequential scan can require PostgreSQL to inspect a large number of rows.
- The query plan provides evidence about the access path; query performance should be evaluated by examining the plan rather than assuming an index is used.
- A B-tree index can make lookups by the indexed column more efficient when the query and data distribution make it useful.
- Indexes have costs: they occupy storage and must be maintained when rows are inserted, updated, or deleted.

## Key takeaway
An index is not a universal performance switch. It should be selected to support real query patterns and verified through `EXPLAIN ANALYZE`.

## Screenshots
Add the original screenshots captured during the lab to this folder and update the image references if needed.

![Query plan before and after indexing](screenshots/01-query-plan.png)
