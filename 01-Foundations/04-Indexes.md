---
tags: [foundations, indexes, performance]
---

# Indexes — Purpose, Cost, Best Practices

> **Summary** — An index is a separate data structure (almost always a **B-tree**) that lets the database find rows by a column's value **without scanning the whole table**. Indexes make reads fast and writes slower; they consume disk and memory. Add them deliberately — for columns you filter, join, or order on at scale. Django auto-indexes PKs and FK columns; everything else is on you.

## What an index actually is

An index is a **separate, sorted lookup** the database keeps alongside your main table. It stores a copy of the indexed column's values in sorted order, and each value points to where the matching row lives in the main table. When you query by that column, the database searches this small, sorted lookup instead of reading every row of the main table.

The everyday parallel is the **index at the back of a textbook**. To find "mitochondria," you don't read every page — you look it up in the alphabetical index at the back, which tells you to flip to page 287. Same idea: a small sorted thing that points into a big unsorted thing.

The data structure most databases use for this is called a **B-tree**. You don't need to know how it works internally to use it well — only this property:

> **Doubling the table size only adds one more step to a lookup.** A table of one billion rows takes about 30 steps to find a value. Two billion rows takes 31.

Without an index, the database has no choice but to compare every row to your query — what's called a **full table scan**. On a billion-row table, that means a billion comparisons instead of 30.

A few terms you'll see in this section and beyond:

- **Cardinality** — how many distinct values a column has. `email` has high cardinality (mostly unique). `is_active` has low cardinality (just `true`/`false`). Indexes help most on high-cardinality columns.
- **Selectivity** — how much an index narrows the result set. A `WHERE id = 42` is highly selective (one row). A `WHERE is_active = true` is barely selective if 90% of rows match.
- **Full table scan** — the database reading every row because no useful index exists. Fine on tiny tables, ruinous on large ones.

## The cost of every index

Indexes are not free. For each index you add:

1. **Disk space** — often 10-30% of the table's size, per index.
2. **Write amplification** — every `INSERT`/`UPDATE`/`DELETE` updates every applicable index.
3. **Memory pressure** — hot indexes compete for the same buffer cache as the table.
4. **VACUUM/maintenance load** (Postgres) — bloat in indexes requires periodic cleanup.

The corollary: **stop adding indexes "just in case."** Indexes that are never read are pure cost.

## What Django auto-indexes

- **Primary keys.** Always. Implicit in `PRIMARY KEY`.
- **Foreign key columns.** Always (unless `db_index=False`).
- **Fields with `unique=True`.** Yes — the unique constraint is implemented via a unique index.
- **`db_index=True` on individual fields.**

So:

```python
class Order(models.Model):
    # id implicitly indexed (PK)
    customer = models.ForeignKey(Customer, on_delete=models.PROTECT)
    # customer_id is implicitly indexed (FK)
    external_ref = models.CharField(max_length=64, unique=True)
    # external_ref is implicitly indexed (UNIQUE)
    placed_at = models.DateTimeField(db_index=True)
    # placed_at gets a btree index
```

## Adding indexes explicitly

For anything beyond single-column indexes, use `Meta.indexes`:

```python
from django.db.models import Index, F

class Order(models.Model):
    customer = models.ForeignKey(Customer, on_delete=models.PROTECT)
    placed_at = models.DateTimeField()
    status = models.CharField(max_length=20)
    total = models.DecimalField(max_digits=10, decimal_places=2)

    class Meta:
        indexes = [
            # Multi-column: (status, placed_at) — order matters!
            Index(fields=["status", "-placed_at"], name="ord_status_placed_idx"),
            # Partial index (Postgres): only pending orders
            Index(
                fields=["customer", "placed_at"],
                name="ord_pending_idx",
                condition=models.Q(status="pending"),
            ),
            # Expression index: lowercase email lookups
            Index(F("status").desc(), name="ord_status_desc_idx"),
        ]
```

SQL (Postgres):

```sql
CREATE INDEX "ord_status_placed_idx" ON "myapp_order" ("status", "placed_at" DESC);
CREATE INDEX "ord_pending_idx" ON "myapp_order" ("customer_id", "placed_at")
    WHERE "status" = 'pending';
CREATE INDEX "ord_status_desc_idx" ON "myapp_order" ("status" DESC);
```

## Multi-column index ordering — leftmost-prefix rule

A B-tree on `(a, b, c)` can efficiently answer:

- `WHERE a = ?`
- `WHERE a = ? AND b = ?`
- `WHERE a = ? AND b = ? AND c = ?`
- `ORDER BY a, b, c`

It **cannot** efficiently answer:

- `WHERE b = ?` (without `a`)
- `WHERE c = ?` (without `a` and `b`)

**Rule of thumb:** put the **most-selective equality column first**, then range/sort columns. Reorder if your query patterns shift.

## When to add an index

- A column is in the **`WHERE` clause** of a frequent query and the table is large enough that sequential scans hurt.
- A column is **joined on** but Django didn't already index it (rare).
- A column is in **`ORDER BY` + `LIMIT`** for a hot query.
- A column is a **`UNIQUE`** business identifier (you get the index for free via `unique=True`).

## When NOT to add an index

- The table has fewer than a few thousand rows. Postgres will sequential-scan it anyway.
- The column has low cardinality (`is_active` boolean) — unless you use a **partial index** for the rare value.
- You haven't measured. `EXPLAIN ANALYZE` is your friend.

## Postgres-specific index types (preview)

| Type | What it's good for |
|---|---|
| **B-tree** | Default. Equality, range, sort, prefix-match. |
| **GIN** | JSONB containment, array containment, full-text search. |
| **GiST** | Geometric, range, full-text (older). |
| **BRIN** | Massive tables where data is naturally clustered by an inserted-at column. |
| **Hash** | Equality only. Rarely worth picking over B-tree. |

See [[05-Databases/01-PostgreSQL-Deep-Dive]] for examples.

## Verifying your indexes are used

```python
print(Order.objects.filter(status="pending", placed_at__gte=last_week).explain())
```

Yields the Postgres `EXPLAIN` plan. Look for:

- `Index Scan using ord_pending_idx` — your index is used.
- `Seq Scan on myapp_order` — your index is not used. Investigate.

Unused indexes can be found in Postgres:

```sql
SELECT schemaname, relname, indexrelname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY relname;
```

Drop them.

## See also

- [[02-Django-ORM/03-Meta-Options]] — `Meta.indexes` syntax in depth.
- [[02-Django-ORM/05-Query-Performance]] — measuring queries.
- [[03-Migrations/03-Zero-Downtime-Patterns]] — `CREATE INDEX CONCURRENTLY`.
- [[05-Databases/01-PostgreSQL-Deep-Dive]] — GIN, GiST, BRIN.
