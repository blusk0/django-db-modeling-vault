---
tags: [orm, performance, n+1]
---

# Query Performance & the N+1 Problem

> **Summary** — Most slow Django code is one of: (a) **N+1 queries** (fix with `select_related`/`prefetch_related`), (b) **missing indexes** (fix with `Meta.indexes` / `db_index`), or (c) **iterating in Python what the DB could do in SQL** (fix with `F()`, `Q()`, `annotate()`, `Subquery`, `bulk_*`). Measure with `EXPLAIN` and `django-debug-toolbar`. Never optimize blindly.

## The N+1 problem

The single most common Django performance bug. Code that *looks* fine:

```python
for book in Book.objects.all():
    print(book.title, book.author.name)
```

Runs **1 + N queries**:

```sql
SELECT * FROM book;                       -- 1 query
SELECT * FROM author WHERE id = 1;        -- N queries (one per book)
SELECT * FROM author WHERE id = 2;
...
```

With 10,000 books this is 10,001 queries. Even at 1ms each, that's 10 seconds.

## `select_related` — for forward FK and OneToOne

Joins in a single SQL query:

```python
for book in Book.objects.select_related("author"):
    print(book.title, book.author.name)
```

SQL:

```sql
SELECT book.*, author.*
FROM book
INNER JOIN author ON book.author_id = author.id;
```

**One query.** Use for `ForeignKey` and `OneToOneField` follows.

Chain across multiple levels:

```python
Order.objects.select_related("customer__primary_address")
```

## `prefetch_related` — for reverse FK and M2M

Joins don't work for one-to-many (would duplicate rows). Django uses **two queries** and stitches in Python:

```python
for author in Author.objects.prefetch_related("books"):
    for book in author.books.all():
        print(book.title)
```

SQL:

```sql
SELECT * FROM author;
SELECT * FROM book WHERE author_id IN (1, 2, 3, ...);
```

**Two queries, regardless of N.**

## Decision flowchart

```mermaid
flowchart TD
    A[Following a relationship?] --> B{Forward FK or OneToOne?}
    B -- yes --> C[select_related]
    B -- no --> D{Reverse FK or M2M?}
    D -- yes --> E[prefetch_related]
    D -- no --> F[Direct attribute, no query]
```

## `Prefetch` — controlling what gets prefetched

```python
from django.db.models import Prefetch

Author.objects.prefetch_related(
    Prefetch(
        "books",
        queryset=Book.objects.filter(published_on__year=2024).select_related("publisher"),
        to_attr="recent_books",
    )
)

for author in qs:
    author.recent_books  # list, already loaded, filtered to 2024 + with publisher
```

Use `Prefetch` when:

- You want to filter or order the prefetched set.
- You want to chain `select_related` inside the prefetch.
- You want a different attribute name (`to_attr`).

## `F()` — refer to a column in the DB

Avoid race conditions and round-trips:

```python
# BAD — race condition
product = Product.objects.get(pk=1)
product.stock -= 1
product.save()

# GOOD — atomic decrement
Product.objects.filter(pk=1).update(stock=F("stock") - 1)
```

## `Q()` — complex `OR` / `NOT` filters

```python
from django.db.models import Q

Order.objects.filter(
    Q(status="pending") | Q(status="paid"),
    placed_at__gte=last_week,
)
```

## `annotate` and `aggregate` — let SQL do the math

```python
from django.db.models import Count, Sum, Avg

Author.objects.annotate(book_count=Count("books"))
Order.objects.aggregate(total_revenue=Sum("total"))
```

Avoid `sum(o.total for o in Order.objects.all())` — that's pulling every row into Python.

## `Subquery` and `OuterRef` — correlated subqueries

```python
from django.db.models import OuterRef, Subquery

latest_status = OrderStatus.objects.filter(
    order=OuterRef("pk")
).order_by("-changed_at").values("status")[:1]

Order.objects.annotate(current_status=Subquery(latest_status))
```

One query, computed in SQL.

## `values` and `values_list` — when you don't need full instances

```python
Order.objects.values("id", "total")          # list of dicts
Order.objects.values_list("id", flat=True)   # flat list of IDs
```

Cheaper than hydrating full model instances.

## `only` and `defer` — fetch a column subset

```python
Order.objects.only("id", "total")            # SELECT only these columns
Order.objects.defer("notes")                 # SELECT all except this
```

Useful when a model has a huge text column you almost never read.

## `iterator()` — for streaming huge result sets

```python
for o in Order.objects.iterator(chunk_size=1000):
    process(o)
```

Loads results in chunks instead of all at once. Critical for tables that won't fit in memory.

## Measuring

### Inside a request

Install [django-debug-toolbar](https://django-debug-toolbar.readthedocs.io/) — it shows every query, duplicates flagged.

### Ad-hoc

```python
from django.db import connection, reset_queries

reset_queries()
list(Book.objects.all())   # force evaluation
for q in connection.queries:
    print(q["sql"], q["time"])
```

(Requires `DEBUG=True`.)

### `EXPLAIN` from the ORM

```python
print(Book.objects.filter(author__name="Ada").explain(analyze=True))
```

Reads like raw Postgres `EXPLAIN ANALYZE`. Look for `Seq Scan` on large tables (bad) and `Index Scan` (good).

## See also

- [[../01-Foundations/04-Indexes]]
- [[04-Managers-and-QuerySets]] — encapsulate optimizations on the queryset.
- [[06-Transactions]]
