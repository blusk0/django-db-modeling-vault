---
tags: [databases, postgresql, contrib]
---

# `django.contrib.postgres` — Postgres-Only Features

> **Summary** — `django.contrib.postgres` is a Django module that exists *because Postgres has features no other backend supports*. Add `"django.contrib.postgres"` to `INSTALLED_APPS` and you unlock `ArrayField`, `HStoreField`, `CITextField`, range fields, exclusion constraints, GIN/GiST/BRIN indexes, trigram similarity, and full-text search helpers. This note is the field-by-field reference.

## Setup

```python
# settings.py
INSTALLED_APPS = [
    ...
    "django.contrib.postgres",
]
```

Some features additionally require Postgres extensions enabled in the DB:

```sql
-- Run as superuser on your database:
CREATE EXTENSION IF NOT EXISTS hstore;
CREATE EXTENSION IF NOT EXISTS citext;
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS unaccent;
CREATE EXTENSION IF NOT EXISTS btree_gin;
```

You can do this via Django migrations using `CreateExtension`:

```python
from django.contrib.postgres.operations import TrigramExtension, HStoreExtension

class Migration(migrations.Migration):
    operations = [
        HStoreExtension(),
        TrigramExtension(),
    ]
```

## Fields

### `ArrayField`

Array of any base field:

```python
from django.contrib.postgres.fields import ArrayField

class Article(models.Model):
    tags = ArrayField(models.CharField(max_length=50), default=list, blank=True)
    scores = ArrayField(models.IntegerField(), size=10, default=list)
```

Queries:

```python
Article.objects.filter(tags__contains=["python"])
Article.objects.filter(tags__contained_by=["python", "django", "orm"])
Article.objects.filter(tags__overlap=["python", "ruby"])
Article.objects.filter(tags__len=3)
Article.objects.filter(tags__0="python")   # first element
```

### `HStoreField`

Sparse string-to-string map. **Use JSONB instead** for new projects (more types, better tooling). HStore is here mostly for legacy schemas.

### `CITextField` / `CIEmailField` / `CICharField`

Case-insensitive text. Implemented via the `citext` extension.

```python
from django.contrib.postgres.fields import CIEmailField

class User(models.Model):
    email = CIEmailField(unique=True)

# Both match the same row:
User.objects.filter(email="Ada@Example.com")
User.objects.filter(email="ada@example.com")
```

### Range fields

```python
from django.contrib.postgres.fields import (
    IntegerRangeField, DateRangeField, DateTimeRangeField,
    DecimalRangeField, BigIntegerRangeField,
)
from psycopg.types.range import DateRange, NumericRange  # psycopg3
# or `from psycopg2.extras import DateRange, NumericRange` for older setups

class Reservation(models.Model):
    period = DateRangeField()
    price_range = DecimalRangeField(null=True, blank=True)

Reservation.objects.create(period=DateRange("2026-01-01", "2026-01-08"))
Reservation.objects.filter(period__contains="2026-01-03")
Reservation.objects.filter(period__overlap=DateRange("2026-01-05", "2026-01-10"))
```

Range fields shine for booking systems, validity periods, price brackets.

## Constraints

### `ExclusionConstraint` (Postgres-only)

The killer feature for booking systems. Ensures no two rows have overlapping ranges:

```python
from django.contrib.postgres.constraints import ExclusionConstraint
from django.contrib.postgres.fields import RangeOperators

class Reservation(models.Model):
    room = models.ForeignKey("Room", on_delete=models.CASCADE)
    period = DateRangeField()

    class Meta:
        constraints = [
            ExclusionConstraint(
                name="no_overlap_per_room",
                expressions=[
                    ("room", RangeOperators.EQUAL),
                    ("period", RangeOperators.OVERLAPS),
                ],
            ),
        ]
```

The DB now **refuses** to record two reservations for the same room with overlapping periods. No application code can mess this up.

## Index types

```python
from django.contrib.postgres.indexes import (
    GinIndex, GistIndex, BrinIndex, HashIndex, BTreeIndex,
    OpClass,
)
```

### Trigram similarity (`pg_trgm`)

Fast fuzzy text search:

```python
from django.contrib.postgres.indexes import GinIndex
from django.contrib.postgres.search import TrigramSimilarity

class Customer(models.Model):
    name = models.CharField(max_length=200)
    class Meta:
        indexes = [GinIndex(name="cust_name_trgm_idx", fields=["name"], opclasses=["gin_trgm_ops"])]

Customer.objects.annotate(
    similarity=TrigramSimilarity("name", "Brandn Lusk")
).filter(similarity__gt=0.3).order_by("-similarity")
```

Faster and saner than `LIKE '%brandn%'` for typo-tolerant search.

## Search helpers

Already covered in [[01-PostgreSQL-Deep-Dive#full-text-search]]. The contrib module provides:

- `SearchVector` — combines fields into a `tsvector`.
- `SearchQuery` — parses a user query into a `tsquery`.
- `SearchRank` — relevance scoring.
- `SearchHeadline` — extract highlighted snippets.
- `TrigramSimilarity`, `TrigramDistance` — fuzzy match.

## Aggregates

`django.contrib.postgres.aggregates` adds Postgres-only aggregates:

```python
from django.contrib.postgres.aggregates import ArrayAgg, JSONBAgg, BoolOr, BoolAnd, StringAgg

Author.objects.annotate(book_titles=ArrayAgg("books__title"))
Order.objects.annotate(line_data=JSONBAgg("lines"))
Customer.objects.annotate(tags=StringAgg("tags__name", delimiter=", "))
```

## See also

- [[01-PostgreSQL-Deep-Dive]]
- [[../01-Foundations/04-Indexes]]
- [[../01-Foundations/05-Constraints]]
- [Django docs: `django.contrib.postgres`](https://docs.djangoproject.com/en/5.0/ref/contrib/postgres/)
