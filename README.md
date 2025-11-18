# SQL Technical Paper

## ACID
- **Atomicity:** Transactions are all-or-nothing; either all operations succeed or none are applied.
- **Consistency:** Transactions move the database from one valid state to another (application constraints and DB rules preserved).
- **Isolation:** Concurrent transactions appear as if they ran serially (various isolation levels trade off strictness vs. performance).
- **Durability:** Once committed, effects persist even after crashes (typically ensured via write-ahead logs).

Short example (transfer):

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

## CAP Theorem
- **Consistency, Availability, Partition tolerance (CAP):** In a distributed system, you can guarantee only two of the three simultaneously under network partitions.
- **Practical note:** In presence of partitions, systems typically choose either CP (consistency over availability) or AP (availability over consistency) depending on application needs.


## Joins
- **Purpose:** Combine rows from two or more tables based on related columns.
- **Common types:** INNER (matching rows only), LEFT/RIGHT OUTER (preserve one side), FULL OUTER (preserve both), CROSS (Cartesian product).
- **Performance:** Joins can be expensive; indexing on join keys and choosing correct join order/algorithms matters.

Example:

```sql
SELECT o.id, c.name
FROM orders o
JOIN customers c ON o.customer_id = c.id;
```

## Aggregations & Filters in Queries
- **Filters (WHERE):** Reduce row set before aggregation; WHERE applies to raw rows.
- **Aggregations:** Functions like `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` compute over groups. Use `GROUP BY` to aggregate per key.
- **HAVING vs WHERE:** `HAVING` filters groups after aggregation; `WHERE` filters rows before grouping.

Example:

```sql
SELECT customer_id, SUM(amount) total
FROM payments
WHERE status = 'completed'
GROUP BY customer_id
HAVING SUM(amount) > 1000;
```

## Normalization
- **Goal:** Reduce redundancy and eliminate update anomalies by organizing schema into normal forms (1NF, 2NF, 3NF, BCNF etc.).
- **Trade-off:** Higher normalization reduces redundancy but can increase need for joins; denormalization is used when reads/performance justify it.

Example (3NF):

```sql
CREATE TABLE authors (id SERIAL PRIMARY KEY, name TEXT);
CREATE TABLE books (id SERIAL PRIMARY KEY, title TEXT, author_id INT REFERENCES authors(id));
```

## Indexes
- **Purpose:** Accelerate lookups, ordering, and join operations by maintaining auxiliary data structures (B-tree, hash, inverted indexes).
- **Costs:** Indexes speed reads but add storage and slow writes (updates/inserts/deletes must maintain indexes).
- **Usage:** Index selective columns, join keys, and frequently filtered or ordered columns.

Example:

```sql
CREATE INDEX idx_payments_customer ON payments(customer_id);
```

## Transactions
- **Definition:** A transaction groups multiple operations into a single unit with ACID guarantees.
- **Lifecycle:** Begin → Execute operations → Commit (make durable) or Rollback (undo).


## Locking Mechanism
- **Purpose:** Coordinate concurrent access to shared data (prevent lost updates, ensure isolation).
- **Types:** Shared (read) vs exclusive (write) locks; table-level vs row-level locking.
- **Alternatives:** Optimistic concurrency control (version checks) avoids long locks, useful for low-conflict workloads.

Example:

```sql
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;
```

## Database Isolation Levels
- **Common levels:** READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE.
- **Phenomena:** Dirty reads, non-repeatable reads, phantom reads — isolation levels prevent different sets of these.
- **Trade-offs:** Higher isolation (SERIALIZABLE) gives stronger correctness but reduces concurrency and performance.

Example:

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

## Triggers
- **Definition:** Procedural code executed automatically in response to data changes (INSERT/UPDATE/DELETE) or other DB events.
- **Use cases:** Auditing, enforcing complex constraints, cascading updates.
- **Caution:** Triggers add implicit logic — can hurt performance and make behavior harder to reason about; prefer declarative constraints when possible.

Example:

```sql
CREATE TRIGGER audit_ins
AFTER INSERT ON orders
FOR EACH ROW EXECUTE FUNCTION audit_log();
```

## Conclusion
- **Design principle:** Choose trade-offs intentionally: consistency vs availability, normalization vs performance, locking vs optimistic concurrency.
- **Practical advice:** Index thoughtfully; prefer clear transactional boundaries; use appropriate isolation levels for correctness; test distributed behavior under partitions.

---

## References

1. PostgreSQL Documentation. https://www.postgresql.org/docs/

2. MySQL Documentation. https://dev.mysql.com/doc/
