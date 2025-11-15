# SQL Database Concepts: A Simplified Overview

## 1. ACID Properties
Guarantee reliable transactions:
- **Atomicity**: All steps succeed or none do.
- **Consistency**: Data remains valid before/after a transaction.
- **Isolation**: Transactions don’t affect each other.
- **Durability**: Committed data is safe even after failures.

## 2. CAP Theorem
A distributed system can guarantee only two:
- **Consistency**
- **Availability**
- **Partition Tolerance**

## 3. Joins
- INNER, LEFT, RIGHT, FULL, CROSS, Self Join

## 4. Aggregations & Filters
- Aggregate functions: COUNT, SUM, AVG, MIN, MAX
- GROUP BY, HAVING

## 5. Normalization
- 1NF, 2NF, 3NF, BCNF
- Reduces redundancy

## 6. Indexes
- Types: Primary, Secondary, Composite, Unique
- Structures: B-Tree, Hash

## 7. Transactions
Commands:
```
BEGIN;
COMMIT;
ROLLBACK;
```

## 8. Locking
- Shared, Exclusive locks
- Row, Page, Table level

## 9. Isolation Levels
- Read Uncommitted, Read Committed, Repeatable Read, Serializable

## 10. Triggers
- BEFORE, AFTER, INSTEAD OF triggers
