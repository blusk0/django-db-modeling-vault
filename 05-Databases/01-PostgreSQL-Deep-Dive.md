---
tags: [databases, postgresql]
---

# PostgreSQL Deep Dive

> **Summary** — PostgreSQL is the right default for Django. It has the richest type system of the supported backends (JSONB, arrays, ranges, geometry, citext), transactional DDL, mature MVCC, and the broadest selection of index types. Most of `django.contrib.postgres` exists because Postgres can do things the other backends can't. This note tours the features you'll lean on.

## Why Postgres + Django is the default

- **Transactional DDL.** A failed migration rolls back. MySQL/MariaDB do not have this — a partially-applied migration is a partially-broken schema.
- **JSONB.** A JSON type with **binary storage, indexes, and rich query operators.**
- **Rich index types.** B-tree, GIN, GiST, BRIN, hash, plus partial and expression variants.
- **Strong constraints.** Deferrable constraints, exclusion constraints, mature CHECK semantics.
- **MVCC done well.** Readers don't block writers; writers don't block readers.
- **Active ecosystem.** PostGIS, TimescaleDB, pgvector for AI workloads.

## Connection settings

```python
# settings.py
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "mydb",
        "USER": "myapp",
        "PASSWORD": os.environ["DB_PASSWORD"],
        "HOST": "db.internal",
        "PORT": "5432",
        "CONN_MAX_AGE": 60,                # persistent connections (seconds)
        "CONN_HEALTH_CHECKS": True,         # since Django 4.1
        "OPTIONS": {
            "connect_timeout": 5,
            "application_name": "myapp-web",   # shows in pg_stat_activity
        },
    }
}
```

Two facts:

- **`CONN_MAX_AGE`** — persistent connections. With pgbouncer in front, you can also use connection pooling.
- **`application_name`** — when you've got a slow query in production, knowing which service caused it is gold.

## Postgres-specific data types (the highlights)

### JSONB

`models.JSONField` on Postgres is **JSONB** — binary, indexed, queryable.

```python
class Event(models.Model):
    payload = models.JSONField(default=dict)

# Lookups
Event.objects.filter(payload__user__role="admin")
# WHERE (payload -> 'user' ->> 'role') = 'admin'

Event.objects.filter(payload__has_key="user_id")
Event.objects.filter(payload__contains={"status": "ok"})
```

### Arrays

```python
from django.contrib.postgres.fields import ArrayField

class Article(models.Model):
    tags = ArrayField(models.CharField(max_length=50), default=list)

Article.objects.filter(tags__contains=["python"])
Article.objects.filter(tags__overlap=["python", "django"])
Article.objects.filter(tags__len=3)
```

### Ranges

```python
from django.contrib.postgres.fields import DateRangeField

class Reservation(models.Model):
    period = DateRangeField()

# Find conflicts
from psycopg.types.range import DateRange
Reservation.objects.filter(period__overlap=DateRange(start, end))
```

### Case-insensitive text

```python
from django.contrib.postgres.fields import CIText

class Email(models.Model):
    address = CIText()  # citext type; case-insensitive equality

Email.objects.filter(address="Ada@Example.com")  # matches "ada@example.com"
```

## Postgres-specific index types

```python
from django.contrib.postgres.indexes import (
    GinIndex, GistIndex, BrinIndex, HashIndex,
)

class Article(models.Model):
    title = models.CharField(max_length=300)
    body = models.TextField()
    tags = ArrayField(models.CharField(max_length=50), default=list)
    payload = models.JSONField(default=dict)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        indexes = [
            # GIN: arrays, JSONB containment, full-text search
            GinIndex(fields=["tags"]),
            GinIndex(fields=["payload"]),

            # BRIN: huge tables clustered by insertion time
            BrinIndex(fields=["created_at"]),
        ]
```

| Type | Best for | Notes |
|---|---|---|
| **B-tree** (default) | Equality, range, sort, prefix-match on text | The right answer 80% of the time |
| **GIN** | JSONB, arrays, full-text vectors | Larger and slower to update; superb for "value contains X" |
| **GiST** | Geometric data, ranges, fuzzy text | Use PostGIS = GiST under the hood |
| **BRIN** | Time-series tables that are physically ordered | Tiny index, only useful when the natural order matches the indexed column |
| **Hash** | Equality only | Rarely worth it over B-tree |

## Full-text search

Postgres has built-in full-text search. Django wraps it in `SearchVector`, `SearchQuery`, `SearchRank`:

```python
from django.contrib.postgres.search import SearchVector, SearchQuery, SearchRank

q = SearchQuery("python framework")
Article.objects.annotate(
    rank=SearchRank(SearchVector("title", "body"), q)
).filter(rank__gte=0.1).order_by("-rank")
```

For performance, store a **persistent `SearchVectorField`** updated via trigger or signal, then index it with GIN. Or use the new generated column pattern in Django 5.0+:

```python
from django.db.models import GeneratedField
from django.contrib.postgres.search import SearchVector

class Article(models.Model):
    title = models.CharField(max_length=300)
    body = models.TextField()
    search_vector = GeneratedField(
        expression=SearchVector("title", "body", config="english"),
        output_field=SearchVectorField(),
        db_persist=True,
    )
    class Meta:
        indexes = [GinIndex(fields=["search_vector"])]
```

## Partial and expression indexes

Already covered briefly in [[../01-Foundations/04-Indexes]]. Both are Postgres-friendly:

```python
from django.db.models import F, Q, Index

class Order(models.Model):
    status = models.CharField(max_length=20)
    placed_at = models.DateTimeField()

    class Meta:
        indexes = [
            # Partial: only pending orders
            Index(
                fields=["placed_at"],
                condition=Q(status="pending"),
                name="ord_pending_placed_idx",
            ),
            # Expression: lowercase email
            Index(F("email").lower(), name="email_lower_idx"),
        ]
```

## Concurrent operations

- **`CREATE INDEX CONCURRENTLY`** via `AddIndexConcurrently` — see [[../03-Migrations/03-Zero-Downtime-Patterns]].
- **`ALTER TABLE ... DETACH PARTITION CONCURRENTLY`** for partition management.
- **`REINDEX CONCURRENTLY`** to rebuild a bloated index without downtime.

## Performance tools to know

- **`EXPLAIN (ANALYZE, BUFFERS)`** — the definitive way to understand a query's plan.
- **`pg_stat_statements`** — extension that aggregates per-query stats.
- **`pg_stat_user_indexes`** — find unused indexes (`WHERE idx_scan = 0`).
- **`pg_stat_user_tables`** — sequential scans vs index scans per table.
- **`auto_explain`** — log slow query plans automatically.

## Connection pooling

Django opens one connection per process/thread. For high-concurrency apps:

- **pgbouncer** in front of Postgres (transaction-pooled). Cheapest, most common.
- **PgPool-II** for more advanced routing.
- Set `DISABLE_SERVER_SIDE_CURSORS = True` in your DB config when using transaction-pooled pgbouncer — server-side cursors don't survive transaction boundaries.

## See also

- [[02-PostgreSQL-Django-Specific]] — `django.contrib.postgres` reference.
- [[../01-Foundations/04-Indexes]]
- [[../03-Migrations/03-Zero-Downtime-Patterns]]
